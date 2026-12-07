# BauHub Work: pliki do pobrania

Aplikacja BauHub Work na komputer: boty z biura AI [BauHub](https://bauhub-pl.de) dostają własną przeglądarkę
i logują się do serwisów, które im dasz. Hasła zostają w sejfie na Twoim komputerze.

To repo ma tylko gotowe pliki instalacyjne (bez kodu źródłowego). Pliki: zakładka
[Releases](https://github.com/jann5/bauhub-work-download/releases/latest).

## Instalacja

**Mac** (macOS 13 lub nowszy): `BauHub-Work-<wersja>-arm64.dmg` dla Apple Silicon (M1 i nowsze),
`BauHub-Work-<wersja>-x64.dmg` dla Maca z procesorem Intel.

1. Otwórz plik `.dmg` i przeciągnij BauHub Work do folderu Aplikacje.
2. Aplikacja nie ma jeszcze podpisu Apple, więc przy pierwszym otwarciu macOS napisze, że nie może sprawdzić
   dewelopera. Otwórz Ustawienia systemowe → Prywatność i ochrona, przewiń w dół i kliknij „Otwórz mimo to”.
3. macOS zapyta o dostęp do „BauHub Work Safe Storage” w pęku kluczy. Wpisz hasło do komputera i kliknij
   „Zawsze pozwalaj”: tam aplikacja trzyma klucz do sejfu haseł.
4. W biurze BauHub: Ustawienia → Połączenia → Komputery biura → „Połącz komputer”. Wpisz kod w aplikacji.

**Windows**: wkrótce.

**Linux i serwer 24/7**: AppImage albo deb (`x86_64`/`amd64` i `arm64`). Serwer bez ekranu (Docker albo systemd):
pobierz `bauhub-work-server-<wersja>.tar.gz` i paczkę `.deb`, potem postępuj według `INSTRUKCJA.md` w archiwum.

## Sprawdzenie pliku

Sumy SHA-256 są w `SHA256SUMS.txt` przy każdym wydaniu i w biurze BauHub (przy przyciskach pobierania).

```sh
shasum -a 256 BauHub-Work-0.1.1-arm64.dmg      # macOS
sha256sum BauHub-Work-0.1.1-amd64.deb          # Linux
certutil -hashfile BauHub-Work-0.1.1-win-x64.exe SHA256   # Windows
```

---

## Deutsch

BauHub Work für den Computer: Die Bots aus dem KI-Büro von [BauHub](https://bauhub-pl.de) bekommen einen eigenen
Browser und melden sich bei den Diensten an, die du freigibst. Passwörter bleiben im Tresor auf deinem Computer.

**Mac**: `.dmg` öffnen und BauHub Work in „Programme“ ziehen. Die App ist noch nicht von Apple signiert: Beim ersten
Öffnen unter Systemeinstellungen → Datenschutz & Sicherheit auf „Dennoch öffnen“ klicken. Beim Zugriff auf
„BauHub Work Safe Storage“ im Schlüsselbund das Computer-Passwort eingeben und „Immer erlauben“ wählen. Danach im BauHub-Büro
unter Ustawienia → Połączenia → Komputery biura auf „Połącz komputer“ klicken und den Code in der App eingeben.

**Windows**: bald verfügbar. **Linux und Server 24/7**: AppImage, deb und `bauhub-work-server-<Version>.tar.gz`.

Lizenzen: Die App enthält Electron, Chromium und Teile von OpenBot (Apache-2.0); die Lizenztexte liegen in der App
(`resources/licenses`).
