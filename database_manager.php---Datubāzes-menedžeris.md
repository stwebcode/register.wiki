# DatabaseManager() klase
Šī klase ir izveidota kā all-in-one risinājums datu apstrādei ar datubāzi. Šī klase piedāvā ne tikai funkcijas, kas strādā ar datubāze, bet arī funkcijas kas pārbauda lietotāja ievadītos datus.

## `__construct() -> DatabaseManager()`
Inicializējot klase, tā vispirms iegūst datus no `config.php` un tad izveido savienojumu ar datubāzi.

## `private _init_db_connection() -> PDO()`
Šī privātā funkcija mēģina pieslēgties datubāzei, izmantojot PDO metodi un dotos datus no `config.php` faila. Vairāk: [PDO Connection](https://phpdelusions.net/pdo#dsn)

## `public get_user(string $username) -> User`
Šī publiskā funkcija mēģina saņemt datus no datubāzes, izmantojot `$username` kā atslēgu. Ja lietotājs netiek atrasts, funkcija atgriež `false`, tomēr ja lietotājs tiek atrasts, tad funkcija atgriež lietotāja datus.

## `public check_username(string $username) -> array('success' => bool, 'error_id' => int)`
Šī funkcija pārbauda vai lietotājvārds ir derīgs pēc drošības principiem kā arī vai šis lietotājvārds jau eksistē datubāzē. Neveiksmīgas pārbaudes gadījumā, funkcija atgriež `array()` kur pirmais index `success` būs `false`, bet otrais, `error_id`, norādīs error ziņojuma ID (šis ID nav nekur globāli sarakstīti ar ziņojumiem). Veiksmīgas pārbaudes gadījumā funkcija atgriež `array()`, kur pirmais index `success` ir `true`, bet `error_id` tiek atgriezts kā `0`.

## `public check_password(string $password) -> array(bool, id)`
Šī funkcija pārbauda vai parole ir derīga pēc drošības principiem. Neveiksmīgas pārbaudes gadījumā, funkcija atgriež `array()` kur pirmais index būs `false`, bet otrais norādīs error ziņojuma ID (šis ID nav nekur globāli sarakstīti ar ziņojumiem). Veiksmīgas pārbaudes gadījumā funkcija atgriež `array()`, kur pirmais index ir `true`.

## `public register(string $username, string $password) -> bool`
Šī funkcija ņem `$username` un `$password`, un mēģina no šiem datiem reģistrēt jaunu lietotāju datubāzē. Šī funkcija veic otrreizēju pārbaudi lietotājvārdam, jo pašlaik datubāzē nav `UNIQUE` constrain pie `username` rindas. Ja funkcija izpildās veiksmīgi, tiek atgriezts `true`, citādāk - `false`. 

## `public login(string $username, string $password) -> User`
Šī funkcija mēģina ar datiem `$username` un `$password` atrast lietotāju, kam šie dati pieder. Ja funkcija izpildās veiksmīgi, tiek atgriezti lietotāja dati, citādāk - `false`.

