## 8 Problem przetwarzania współbieżnego

Każde żądanie do API jest obsługiwane w osobnej gorutynie, a przy kilku instancjach API także w osobnych procesach. Wiele żądań dotyczących tego samego parkingu czy tej samej rezerwacji może więc wykonywać się jednocześnie. Problem pojawia się wtedy, gdy operacja najpierw odczytuje dane, sprawdza na ich podstawie warunek, a dopiero potem zapisuje zmianę. Między odczytem a zapisem inne żądanie może zmienić te same dane, przez co sprawdzony warunek przestaje być prawdziwy.

Poniżej opisano dwa takie scenariusze, po jednym dla każdego rodzaju naruszenia, oraz mechanizmy, które im zapobiegają. Baza PostgreSQL działa na domyślnym poziomie izolacji `READ COMMITTED`, w którym transakcja widzi tylko dane zatwierdzone przez inne transakcje.

*Scenariusz 1 - przekroczenie limitu miejsc na parkingu*

Reguła: liczba nieanulowanych rezerwacji na parkingu nakładających się na dany przedział czasu nie może przekroczyć pojemności parkingu (warunek przejścia T1).

Parking ma pojemność 50, a na wybrany termin istnieje już 49 rezerwacji, więc zostało jedno miejsce. Dwóch Klientów w tej samej chwili tworzy rezerwację na ten termin. Gdyby metoda `Create` sprawdzała limit bez blokady, przebieg mógłby wyglądać tak:

| Czas | Wątek A - Klient 1: utwórz rezerwację        | Wątek B - Klient 2: utwórz rezerwację                  | Rezerwacje na termin w bazie |
|------|----------------------------------------------|--------------------------------------------------------|------------------------------|
| t1   | `BEGIN`                                      |                                                        | 49                           |
| t2   | liczy rezerwacje: 49 < 50, warunek spełniony |                                                        | 49                           |
| t3   |                                              | `BEGIN`                                                | 49                           |
| t4   |                                              | liczy rezerwacje: 49 < 50, warunek spełniony           | 49                           |
| t5   | `INSERT` rezerwacji A, `COMMIT`              |                                                        | 50                           |
| t6   |                                              | `INSERT` rezerwacji B, `COMMIT`                        | **51**                       |

* **Stan oczekiwany:** 50 rezerwacji. Jedno z żądań zostaje odrzucone odpowiedzią `409 Conflict` (brak wolnych miejsc).
* **Stan faktyczny:** 51 rezerwacji przy pojemności 50. W chwili t4 wątek B nie widzi jeszcze niezatwierdzonej rezerwacji A, więc oba wątki uznały, że miejsce jest wolne. Rezerwacja miała gwarantować miejsce, a w tym terminie jeden z pojazdów go nie dostanie.

Ten sam problem wystąpi, gdy z ostatniego miejsca jednocześnie korzysta rezerwacja (T1) i pojazd bez rezerwacji podjeżdżający pod szlaban (P2), bo obie operacje korzystają z jednej puli miejsc. Analogicznie dwa równoległe żądania tego samego Klienta mogłyby przekroczyć limit jego bieżących i przyszłych rezerwacji.

**Mechanizm: blokada pesymistyczna wiersza (`SELECT ... FOR UPDATE`)**

Każda operacja, która sprawdza wolne miejsca i zajmuje miejsce na parkingu, zaczyna transakcję od zablokowania wiersza tego parkingu w tabeli `parking`. Druga transakcja, która chce zablokować ten sam wiersz, czeka, aż pierwsza się zakończy. Sprawdzenie warunku i zapis wykonują się więc dla danego parkingu po kolei, a nie na przemian:

| Czas | Wątek A - Klient 1: utwórz rezerwację                        | Wątek B - Klient 2: utwórz rezerwację                                              | Rezerwacje na termin w bazie |
|------|--------------------------------------------------------------|------------------------------------------------------------------------------------|------------------------------|
| t1   | `BEGIN`, `SELECT ... FROM parking ... FOR UPDATE` (blokada)  |                                                                                    | 49                           |
| t2   |                                                              | `BEGIN`, `SELECT ... FROM parking ... FOR UPDATE`, czeka na A                      | 49                           |
| t3   | liczy rezerwacje: 49 < 50, `INSERT`, `COMMIT` (zwolnienie blokady) | czeka                                                                        | 50                           |
| t4   |                                                              | dostaje blokadę, liczy rezerwacje: 50, brak miejsca, `ROLLBACK`, odpowiedź `409`   | 50                           |

Blokada obejmuje tylko jeden parking, więc żądania dotyczące różnych parkingów nie czekają na siebie. Działa też przy wielu instancjach API, bo zakłada ją baza danych, wspólna dla wszystkich instancji, a nie pamięć procesu (zob. *Skalowalność*). Tak działa metoda `Create` z listingu 2.3.2. Tej samej blokady używa rejestracja wjazdu przez terminal:

```go
package terminal

import (
	"context"
	"errors"
	"time"

	"github.com/google/uuid"
	"github.com/jmoiron/sqlx"
)

var ErrParkingFull = errors.New("terminal: parking full")

type Service struct {
	db *sqlx.DB
}

func (s *Service) RegisterEntry(ctx context.Context, parkingID, vehicleID uuid.UUID) error {
	tx, err := s.db.BeginTxx(ctx, nil)
	if err != nil {
		return err
	}
	defer tx.Rollback()

	// ta sama blokada co w reservation.Create, więc wjazd i rezerwacja nie zajmą jednego miejsca
	var capacity int
	err = tx.GetContext(ctx, &capacity,
		`SELECT capacity FROM parking WHERE parking_id = $1 FOR UPDATE`, parkingID)
	if err != nil {
		return err
	}

	hasReservation, err := hasActiveReservation(ctx, tx, parkingID, vehicleID)
	if err != nil {
		return err
	}
	if !hasReservation { // P2: pojazd bez rezerwacji potrzebuje wolnego miejsca
		active, err := countActiveReservations(ctx, tx, parkingID)
		if err != nil {
			return err
		}
		withoutReservation, err := countVehiclesWithoutReservation(ctx, tx, parkingID)
		if err != nil {
			return err
		}
		if withoutReservation >= capacity-active {
			return ErrParkingFull
		}
	}

	_, err = tx.ExecContext(ctx, `
		INSERT INTO parking_events (event_id, vehicle_id, parking_id, event_time, event_type)
		VALUES ($1, $2, $3, $4, 'ENTRY')`,
		uuid.New(), vehicleID, parkingID, time.Now())
	if err != nil {
		return err
	}
	return tx.Commit()
}
```
Listing 3.2.1 - Rejestracja wjazdu z blokadą wiersza parkingu w pakiecie `terminal`

Funkcje `hasActiveReservation`, `countActiveReservations` i `countVehiclesWithoutReservation` wykonują zapytania z `count(*)` w ramach tej samej transakcji `tx`, podobnie jak zapytania w listingu 2.3.2. Wszystkie odczyty wykonują się po założeniu blokady, więc widzą stan zatwierdzony przez wcześniejsze transakcje na tym parkingu.

Transakcje zawsze blokują wiersze w tej samej kolejności: najpierw parking, potem Klienta (listing 2.3.2). Dwie transakcje nie mogą więc czekać na siebie nawzajem, czyli nie dojdzie do zakleszczenia.

*Scenariusz 2 - niedozwolona zmiana stanu rezerwacji*

Reguła: rezerwacja anulowana nie może zostać opłacona, a rezerwacja opłacona może być anulowana tylko przejściem T5, ze zwrotem środków (diagram stanów rezerwacji, rozdz. 2).

Rezerwacja jest w stanie *Nieopłacona* i zaczyna się za dwa dni. Klient opłacił ją u operatora płatności i zaraz potem w drugiej karcie przeglądarki ją odwołał. Powiadomienie operatora o płatności (T2) i żądanie odwołania (T3) docierają do API w tej samej chwili. Gdyby obie operacje najpierw odczytywały stan rezerwacji, a potem go zmieniały, przebieg mógłby wyglądać tak:

| Czas | Wątek A - Klient: odwołaj rezerwację (T3)                               | Wątek B - Operator: powiadomienie o płatności (T2)                      | Rezerwacja w bazie                                |
|------|-------------------------------------------------------------------------|-------------------------------------------------------------------------|---------------------------------------------------|
| t1   | odczyt: `is_paid = false`, `cancelled_at` puste, odwołanie bez zwrotu dozwolone |                                                                 | `is_paid = false`, `cancelled_at` puste           |
| t2   |                                                                         | odczyt: `is_paid = false`, `cancelled_at` puste, opłacenie dozwolone    | `is_paid = false`, `cancelled_at` puste           |
| t3   | `UPDATE ... SET cancelled_at = now()`, `COMMIT`                         |                                                                         | `is_paid = false`, `cancelled_at = t3`            |
| t4   |                                                                         | `UPDATE ... SET is_paid = true`, `COMMIT`                               | **`is_paid = true`, `cancelled_at = t3`**         |

* **Stan oczekiwany:** albo rezerwacja *Anulowana* i nieopłacona, a otrzymana płatność zostaje zwrócona, albo rezerwacja *Opłacona*, a odwołanie podlega zasadom T5.
* **Stan faktyczny:** rezerwacja jest jednocześnie anulowana i opłacona. Takiego stanu nie ma na diagramie stanów. Klient zapłacił za rezerwację, z której nie może skorzystać, a pieniądze nie zostaną zwrócone, bo odwołanie (T3) dotyczyło rezerwacji nieopłaconej.

Do podobnych błędów prowadzi:

* opłacenie rezerwacji (T2) w tej samej chwili, w której System anuluje ją jako nieopłaconą po upływie terminu (T4),
* podwójne odwołanie opłaconej rezerwacji (T5), np. dwukrotne kliknięcie przycisku, po którym oba żądania zleciłyby zwrot środków.

**Mechanizm: warunkowa zmiana stanu w jednym zapytaniu**

Sprawdzenie stanu i jego zmiana odbywają się w jednym poleceniu `UPDATE`, którego warunek `WHERE` opisuje stan wymagany przez dane przejście. PostgreSQL blokuje zmieniany wiersz. Jeżeli w tym samym czasie inne polecenie zmienia ten wiersz, drugie czeka na zatwierdzenie pierwszego, a potem sprawdza warunek `WHERE` jeszcze raz na nowej wersji wiersza. Liczba zmienionych wierszy mówi, czy przejście się udało:

| Czas | Wątek A - Klient: odwołaj rezerwację (T3)                                                   | Wątek B - Operator: powiadomienie o płatności (T2)                                                         | Rezerwacja w bazie                       |
|------|---------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|------------------------------------------|
| t1   | `UPDATE ... SET cancelled_at = now() WHERE cancelled_at IS NULL AND ...`, blokada wiersza   |                                                                                                            | `is_paid = false`, `cancelled_at` puste  |
| t2   |                                                                                             | `UPDATE ... SET is_paid = true WHERE is_paid = false AND cancelled_at IS NULL AND ...`, czeka na A         | `is_paid = false`, `cancelled_at` puste  |
| t3   | 1 zmieniony wiersz, `COMMIT`, odpowiedź `200`                                               | czeka                                                                                                      | `is_paid = false`, `cancelled_at = t3`   |
| t4   |                                                                                             | warunek sprawdzony ponownie: `cancelled_at` nie jest puste, 0 zmienionych wierszy, zlecenie zwrotu płatności | `is_paid = false`, `cancelled_at = t3`   |

Gdyby powiadomienie dotarło pierwsze, rezerwacja zostałaby opłacona, a odwołanie sprawdziłoby już warunek T5 (z minimalnym wyprzedzeniem anulowania) i zwróciło informację o potrzebie zwrotu środków. W obu kolejnościach wynik jest jednym ze stanów z diagramu. Przy podwójnym odwołaniu tylko pierwsze żądanie zmieni wiersz, więc zwrot zostanie zlecony raz.

```go
package reservation

import (
	"context"
	"database/sql"
	"errors"

	"github.com/google/uuid"
)

var (
	ErrCannotCancel = errors.New("reservation: cannot be cancelled")
	ErrCannotPay    = errors.New("reservation: cannot be paid")
)

// Cancel realizuje przejścia T3 i T5. Zwraca true, gdy trzeba zwrócić Klientowi środki.
func (s *Service) Cancel(ctx context.Context, clientID, reservationID uuid.UUID) (bool, error) {
	var wasPaid bool
	err := s.db.GetContext(ctx, &wasPaid, `
		UPDATE reservation r
		SET cancelled_at = now()
		FROM vehicle v, parking p
		WHERE r.reservation_id = $1
		  AND v.vehicle_id = r.vehicle_id AND v.client_id = $2
		  AND p.parking_id = r.parking_id
		  AND r.cancelled_at IS NULL
		  AND (
		        (NOT r.is_paid AND now() < r.reservation_start_date)
		     OR (r.is_paid AND now() <= r.reservation_start_date
		                              - p.min_cancellation_time_in_advance_min * interval '1 minute')
		  )
		RETURNING r.is_paid`, reservationID, clientID)
	if errors.Is(err, sql.ErrNoRows) {
		return false, ErrCannotCancel
	}
	return wasPaid, err
}

// MarkPaid realizuje przejście T2 po powiadomieniu operatora płatności.
func (s *Service) MarkPaid(ctx context.Context, reservationID uuid.UUID) error {
	res, err := s.db.ExecContext(ctx, `
		UPDATE reservation
		SET is_paid = true
		WHERE reservation_id = $1
		  AND is_paid = false
		  AND cancelled_at IS NULL
		  AND now() < reservation_start_date`, reservationID)
	if err != nil {
		return err
	}
	n, err := res.RowsAffected()
	if err != nil {
		return err
	}
	if n == 0 {
		return ErrCannotPay
	}
	return nil
}
```
Listing 3.2.2 - Warunkowe przejścia stanu rezerwacji w pakiecie `reservation`

* `Cancel` zmienia rezerwację tylko wtedy, gdy należy ona do pojazdu Klienta z tokenu, nie jest jeszcze anulowana i spełnia warunek T3 albo T5. `RETURNING r.is_paid` zwraca stan opłacenia w chwili anulowania, a na jego podstawie handler zleca zwrot środków. Brak zmienionego wiersza oznacza, że przejście jest niedozwolone (np. rezerwacja już anulowana), i handler odpowiada `409 Conflict`.
* `MarkPaid` ustawia `is_paid` tylko dla rezerwacji nieopłaconej, nieanulowanej i jeszcze nierozpoczętej. Błąd `ErrCannotPay` oznacza, że płatność dotarła za późno albo dotyczy rezerwacji anulowanej. Handler powiadomienia potwierdza wtedy operatorowi odbiór powiadomienia i zleca zwrot płatności. To samo zabezpiecza przed ponownym powiadomieniem o tej samej płatności, bo drugie wywołanie nie zmieni już wiersza.
* Zadanie okresowe Systemu anulujące nieopłacone rezerwacje (T4) używa tego samego wzorca (`UPDATE ... SET cancelled_at = now() WHERE is_paid = false AND cancelled_at IS NULL AND reservation_start_date <= now()`), więc nie anuluje rezerwacji opłaconej chwilę wcześniej.

*Podsumowanie mechanizmów*

| Problem                                                          | Przejścia      | Mechanizm                                                                 |
|------------------------------------------------------------------|----------------|---------------------------------------------------------------------------|
| Przekroczenie pojemności parkingu                                | T1, P2         | Blokada pesymistyczna wiersza parkingu (`SELECT ... FOR UPDATE`)          |
| Przekroczenie limitu rezerwacji Klienta                          | T1             | Blokada pesymistyczna wiersza Klienta (`SELECT ... FOR UPDATE`)           |
| Niedozwolona zmiana stanu rezerwacji (opłacenie po anulowaniu, podwójne odwołanie) | T2, T3, T4, T5 | Warunkowy `UPDATE` z warunkiem stanu w `WHERE` i sprawdzeniem liczby zmienionych wierszy |
