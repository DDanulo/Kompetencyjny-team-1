## 7 Uwierzytelnianie i kontrola dostępu

*Rodzaj poświadczenia*

Część systemu działająca w kontekście użytkownika uzyskuje autoryzację w kontekście serwera na dwa sposoby, zależnie od rodzaju klienta:

| Klient                                     | Poświadczenie                                                   | Jak jest uzyskiwane                                                                                                                         |
|--------------------------------------------|-----------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| Aplikacja SPA (Klient, Administrator)      | Token dostępu **JWT** w nagłówku `Authorization: Bearer <token>` | Po zalogowaniu loginem i hasłem (`POST /api/auth/login`) serwer wydaje token ważny 15 minut. Po jego wygaśnięciu użytkownik loguje się ponownie. |
| Terminal parkingowy                        | **Certyfikat klienta X.509** (mTLS)                             | Każdy terminal dostaje własny certyfikat wystawiony przez wewnętrzny urząd certyfikacji systemu (rozdz. 3).                                |
| Gość                                       | Brak                                                            | Punkty końcowe Gościa (lista parkingów, dostępność miejsc) nie wymagają poświadczenia.                                                      |

Dane logowania przechowuje tabela `account` (login, skrót hasła, rola i identyfikator Klienta). Hasło jest sprawdzane tylko raz, przy logowaniu, a później każde żądanie niesie token.

*Wykrywanie zmanipulowania poświadczeń*

Treść tokenu nie jest szyfrowana. Użytkownik może ją odczytać i zmienić w swojej przeglądarce, np. podmienić `role` na `ADMIN` albo `sub` na identyfikator innego Klienta. Taka zmiana zostaje wykryta dzięki podpisowi cyfrowemu:

* Serwer podpisuje token algorytmem HMAC-SHA256. Podpis to skrót nagłówka i treści wyliczony z tajnym kluczem, który jest przechowywany na serwerach API. Klucz pochodzi z menedżera sekretów i nigdy nie trafia do kontekstu użytkownika.
* Przy każdym żądaniu API wylicza podpis jeszcze raz z otrzymanego nagłówka i treści i porównuje go z podpisem w tokenie. Zmiana choćby jednego znaku w treści daje inny skrót, a bez klucza nie da się wyliczyć pasującego podpisu. Niezgodny podpis kończy się odpowiedzią `401 Unauthorized`.
* API przyjmuje tylko algorytm `HS256`. Token z nagłówkiem `"alg": "none"` (bez podpisu) albo z innym algorytmem jest odrzucany, zanim sprawdzi się jego treść.
* API sprawdza też `exp` i `iss`. Wydłużenie ważności tokenu wymagałoby zmiany treści, więc również zostanie wykryte przez podpis.

*Autoryzacja w warstwie logiki*

Autoryzacja odbywa się na dwóch poziomach:

1. **Rola** - pośrednik (*middleware*) Gina sprawdza token i rolę, zanim żądanie trafi do handlera. Punkty końcowe Klienta wymagają roli `CLIENT`, a zarządzanie parkingami roli `ADMIN`.
2. **Właściciel danych** - logika biznesowa wykonuje operacje tylko na danych zalogowanego Klienta. Identyfikator Klienta zawsze pochodzi z podpisanego tokenu, a nigdy z treści żądania czy adresu URL.

```go
package auth

import (
	"net/http"
	"strings"
	"time"

	"github.com/gin-gonic/gin"
	"github.com/golang-jwt/jwt/v5"
	"github.com/google/uuid"
)

type Role string

const (
	RoleClient Role = "CLIENT"
	RoleAdmin  Role = "ADMIN"

	issuer     = "parking-api"
	tokenTTL   = 15 * time.Minute
	subjectKey = "auth.subject"
)

type Claims struct {
	Role Role `json:"role"`
	jwt.RegisteredClaims
}

var signingKey []byte // ustawiany przy starcie programu z menedżera sekretów

func SetSigningKey(key []byte) {
	signingKey = key
}

// Issue wydaje token po poprawnym zalogowaniu.
func Issue(subject uuid.UUID, role Role) (string, error) {
	now := time.Now()
	claims := Claims{
		Role: role,
		RegisteredClaims: jwt.RegisteredClaims{
			Subject:   subject.String(),
			Issuer:    issuer,
			IssuedAt:  jwt.NewNumericDate(now),
			ExpiresAt: jwt.NewNumericDate(now.Add(tokenTTL)),
		},
	}
	return jwt.NewWithClaims(jwt.SigningMethodHS256, claims).SignedString(signingKey)
}

func RequireClient() gin.HandlerFunc { return require(RoleClient) }

func RequireAdmin() gin.HandlerFunc { return require(RoleAdmin) }

func require(role Role) gin.HandlerFunc {
	return func(c *gin.Context) {
		raw, ok := strings.CutPrefix(c.GetHeader("Authorization"), "Bearer ")
		if !ok {
			c.AbortWithStatusJSON(http.StatusUnauthorized, gin.H{"error": "brak tokenu"})
			return
		}

		var claims Claims
		_, err := jwt.ParseWithClaims(raw, &claims,
			func(*jwt.Token) (any, error) { return signingKey, nil },
			jwt.WithValidMethods([]string{jwt.SigningMethodHS256.Alg()}),
			jwt.WithIssuer(issuer),
			jwt.WithExpirationRequired(),
		)
		if err != nil {
			c.AbortWithStatusJSON(http.StatusUnauthorized, gin.H{"error": "niepoprawny token"})
			return
		}

		if claims.Role != role {
			c.AbortWithStatusJSON(http.StatusForbidden, gin.H{"error": "brak uprawnień"})
			return
		}

		subject, err := uuid.Parse(claims.Subject)
		if err != nil {
			c.AbortWithStatusJSON(http.StatusUnauthorized, gin.H{"error": "niepoprawny token"})
			return
		}
		c.Set(subjectKey, subject)
		c.Next()
	}
}

// ClientID zwraca identyfikator Klienta z tokenu sprawdzonego przez RequireClient.
func ClientID(c *gin.Context) uuid.UUID {
	return c.MustGet(subjectKey).(uuid.UUID)
}
```
Listing 3.1.1 - Wydawanie i sprawdzanie tokenu w pakiecie `auth`

`ParseWithClaims` dekoduje token, wylicza podpis kluczem `signingKey` i porównuje go z podpisem z tokenu. Opcja `WithValidMethods` odrzuca token z innym algorytmem niż `HS256`, a `WithIssuer` i `WithExpirationRequired` wymagają poprawnego wystawcy i niewygasłego tokenu. Dopiero gdy wszystkie te warunki są spełnione, pośrednik sprawdza rolę i zapisuje identyfikator z tokenu w kontekście żądania.

Przykładem jest przypadek użycia *Przeglądaj swoje rezerwacje* (`GET /api/reservations`) oraz *Edytuj parametry parkingu* Administratora (`PUT /api/admin/parkings/:id`). Funkcja `NewRouter` to rozszerzona wersja tej z listingu 2.2.2, która rejestruje więcej punktów końcowych:

```go
package api

func NewRouter(reservations *reservation.Service, parkings *parking.Service) *gin.Engine {
	h := &handler{reservations: reservations, parkings: parkings}
	r := gin.New()

	r.GET("/api/parkings", h.listParkings) // Gość, bez poświadczenia

	client := r.Group("/api", auth.RequireClient())
	client.POST("/reservations", h.createReservation)
	client.GET("/reservations", h.listMyReservations)

	admin := r.Group("/api/admin", auth.RequireAdmin())
	admin.PUT("/parkings/:id", h.updateParking)

	return r
}

func (h *handler) listMyReservations(c *gin.Context) {
	list, err := h.reservations.ListByClient(c.Request.Context(), auth.ClientID(c))
	if err != nil {
		slog.ErrorContext(c.Request.Context(), "request failed", "err", err)
		c.JSON(http.StatusInternalServerError, gin.H{"error": "błąd serwera"})
		return
	}
	c.JSON(http.StatusOK, list)
}
```
Listing 3.1.2 - Przypisanie ról do punktów końcowych w pakiecie `api`

```go
package reservation

func (s *Service) ListByClient(ctx context.Context, clientID uuid.UUID) ([]Reservation, error) {
	list := []Reservation{}
	err := s.db.SelectContext(ctx, &list, `
		SELECT r.reservation_id, r.vehicle_id, r.parking_id,
		       r.reservation_start_date, r.reservation_end_date, r.is_paid
		FROM reservation r
		JOIN vehicle v ON v.vehicle_id = r.vehicle_id
		WHERE v.client_id = $1
		ORDER BY r.reservation_start_date DESC`, clientID)
	return list, err
}
```
Listing 3.1.3 - Odczyt rezerwacji zalogowanego Klienta w pakiecie `reservation`

Przebieg autoryzacji dla `GET /api/reservations`:

1. Żądanie bez tokenu, z tokenem o zmienionej treści albo z tokenem wygasłym kończy się w `auth.RequireClient` odpowiedzią `401 Unauthorized`, a handler w ogóle się nie wykonuje.
2. Poprawny token Administratora ma rolę `ADMIN`, więc `RequireClient` zwraca `403 Forbidden`. Tak samo token Klienta nie przejdzie przez grupę `/api/admin`.
3. Dla poprawnego tokenu Klienta handler pobiera identyfikator przez `auth.ClientID` i przekazuje go do `ListByClient`. Zapytanie zwraca tylko rezerwacje pojazdów tego Klienta. Żądanie nie ma parametru wskazującego Klienta, więc nie da się w nim podać cudzego identyfikatora.

Tę samą zasadę stosują operacje na pojedynczym obiekcie. Metoda `Create` (listing 2.3.2) sprawdza, czy pojazd należy do Klienta z tokenu, a odwołanie rezerwacji (listing 3.2.2) zmienia tylko rezerwację pojazdu tego Klienta.

Punkty końcowe terminali chroni analogiczny pośrednik `auth.RequireTerminal`, który zamiast tokenu sprawdza identyfikator terminala przekazany przez load balancer po weryfikacji certyfikatu i odrzuca żądanie z kodem `401`, gdy go brakuje.
