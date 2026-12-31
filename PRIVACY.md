[English](#key-macro-privacy-policy) · [Bosanski](#politika-privatnosti-za-key-macro)

# Key Macro privacy policy

Version 2, 31 December 2026. Applies to the Key Macro app for Windows published by Zijo05 on GitHub.

## Summary

- The app has to see your key presses to work. It does not keep a log of them.
- What you type is saved only if you record it and then save that recording as a macro.
- Everything stays on your computer. The app has no network code and sends nothing to the author or anyone else.

## What the app can see

- Keyboard: while the app is running, Windows passes it every key you press in other programs, including while you type passwords. This is how it notices your hotkeys. It also happens while macros are turned OFF, because the app must still notice the on/off hotkey. Windows does not pass on keys typed on the lock screen, in administrator prompts, or in programs run as administrator unless Key Macro is also run as administrator.
- Each key is compared with your hotkeys and then forgotten. The app only remembers, in memory, which keys are being held down at that moment.
- Mouse: clicks and scrolling are seen only while you are recording with the mouse option on. Pointer movement also reaches the app during that time, but it is ignored. The auto clicker and the Pick spot button read the position of the pointer.
- Windows under the pointer: while auto clicking or recording the mouse, the app checks whether the window under the pointer is its own. It does not read or save the names or contents of other windows.
- The language and the light or dark mode of Windows are read when the app starts, to choose its first language and theme.

The app does not take screenshots and does not use the clipboard, microphone, camera or location.

## Recording

- Recording starts and stops only when you press the recording hotkey or button.
- While it runs, the app records every key you press, with timing. If the mouse options are on, it also records clicks, scrolling and where on the screen they happened. This includes passwords and private messages if you type them, so do not type them while recording.
- An unsaved recording is kept only in memory. It is gone when you make a new recording or close the app.
- If you save it as a macro, it is written to the current preset file.

## What is saved on your computer

Everything is in the folder %APPDATA%\KeyMacro:

- settings.xml: your hotkeys, language, theme, recording options, active preset, and which version of this policy you accepted.
- presets: one file per preset with your macros, saved recordings and auto clicker settings, including a fixed click position if you chose one.
- settings.xml.bad: a copy of the settings file, made only if it could not be read.

These files are plain text and are not encrypted. Anyone who can open your files can read them, including anything typed in a saved recording. On some work or school computers, Windows may copy this folder to the organisation's servers. Backup programs may copy it too.

If you give a preset file to someone, you also give them everything in its recordings.

## What is sent

Nothing. The app has no accounts, advertising, analytics, tracking, crash reports or automatic updates. The author cannot see how you use the app.

The key presses and clicks that your macros create go to the program you are using, just as if you had made them yourself.

## Other companies

- GitHub hosts the download and handles your visit under its own privacy policy. The author can see how many times a file was downloaded and general visitor statistics that GitHub provides.
- Windows may check downloaded files with Microsoft, for example through SmartScreen, under Microsoft's privacy policy.

Key Macro does not control either of these.

## Deleting your data

- Removing a macro or preset in the app removes it from the saved files.
- To delete everything, close the app and delete the folder %APPDATA%\KeyMacro and KeyMacro.exe. Copies you shared or backed up are not affected.
- There is nothing to request from the author, because the author has none of your data.

## Your choice

You must accept this policy to use the app. Until you do, it does not listen to the keyboard or mouse and saves nothing. If you decline, it closes. If you change your mind later, stop using the app and delete its files as described above.

## Changes and contact

If this policy changes, a new version of the app will ask you to accept it again. Questions can be asked at github.com/Zijo05/key-macro under Issues. Issues are public, so do not include private information.

---

# Politika privatnosti za Key Macro

Verzija 2, 31. decembar 2026. Odnosi se na program Key Macro za Windows koji na GitHubu objavljuje Zijo05.

## Ukratko

- Program mora vidjeti koje tipke pritišćeš da bi radio. Ne vodi evidenciju o njima.
- Ono što kucaš čuva se samo ako to snimiš i zatim snimak sačuvaš kao makro.
- Sve ostaje na tvom računaru. Program nema mrežnog koda i ništa ne šalje ni autoru ni bilo kome drugom.

## Šta program može vidjeti

- Tastatura: dok program radi, Windows mu prosljeđuje svaku tipku koju pritisneš u drugim programima, i dok kucaš lozinke. Tako prepoznaje tvoje tipke za makroe. To se dešava i kad su makroi ISKLJUČENI, jer program i tada mora prepoznati tipku za uključivanje. Windows ne prosljeđuje tipke sa zaključanog ekrana, iz administratorskih upita, ni iz programa pokrenutih kao administrator, osim ako je i Key Macro pokrenut kao administrator.
- Svaka tipka se uporedi s tvojim tipkama za makroe i zatim zaboravi. Program samo u memoriji pamti koje se tipke u tom trenutku drže.
- Miš: klikovi i scroll se vide samo dok snimaš s uključenom opcijom za miš. Tada do programa dolazi i kretanje pokazivača, ali ga on zanemaruje. Auto clicker i dugme Odaberi mjesto čitaju poziciju pokazivača.
- Prozor ispod pokazivača: tokom automatskog klikanja ili snimanja miša program provjerava da li je prozor ispod pokazivača njegov. Ne čita i ne čuva imena ni sadržaj drugih prozora.
- Jezik i svijetli ili tamni način rada Windowsa čitaju se pri pokretanju, da bi se odabrali početni jezik i tema programa.

Program ne pravi snimke ekrana i ne koristi clipboard, mikrofon, kameru ni lokaciju.

## Snimanje

- Snimanje počinje i prestaje samo kad pritisneš tipku ili dugme za snimanje.
- Dok traje, program snima svaku tipku koju pritisneš, zajedno s vremenom. Ako su uključene opcije za miš, snima i klikove, scroll i mjesto na ekranu gdje su se desili. To uključuje lozinke i privatne poruke ako ih kucaš, zato ih ne kucaj dok snimanje traje.
- Snimak koji nisi sačuvao postoji samo u memoriji. Nestaje kad napraviš novi snimak ili zatvoriš program.
- Ako ga sačuvaš kao makro, upisuje se u fajl trenutnog preseta.

## Šta se čuva na tvom računaru

Sve je u folderu %APPDATA%\KeyMacro:

- settings.xml: tvoje tipke, jezik, tema, opcije snimanja, aktivni preset i verzija ove politike koju si prihvatio.
- presets: po jedan fajl za svaki preset, s tvojim makroima, sačuvanim snimcima i podešavanjima auto clickera, uključujući stalno mjesto klika ako si ga odabrao.
- settings.xml.bad: kopija fajla s podešavanjima, nastaje samo ako se on nije mogao pročitati.

Ovi fajlovi su običan tekst i nisu šifrovani. Može ih pročitati svako ko može otvoriti tvoje fajlove, uključujući sve što je otkucano u sačuvanom snimku. Na nekim poslovnim ili školskim računarima Windows može kopirati ovaj folder na servere organizacije. Mogu ga kopirati i programi za backup.

Ako nekome daš fajl preseta, daješ mu i sve što je u njegovim snimcima.

## Šta se šalje

Ništa. Program nema korisničke naloge, reklame, analitiku, praćenje, izvještaje o greškama ni automatska ažuriranja. Autor ne može vidjeti kako koristiš program.

Pritisci tipki i klikovi koje prave tvoji makroi idu programu koji koristiš, kao da si ih sam napravio.

## Druge kompanije

- GitHub čuva fajl za preuzimanje i tvoju posjetu obrađuje po svojoj politici privatnosti. Autor može vidjeti koliko je puta fajl preuzet i opću statistiku posjeta koju daje GitHub.
- Windows može provjeriti preuzete fajlove kod Microsofta, npr. kroz SmartScreen, po Microsoftovoj politici privatnosti.

Key Macro ne upravlja ničim od ovoga.

## Brisanje podataka

- Kad u programu ukloniš makro ili preset, on se uklanja iz sačuvanih fajlova.
- Da obrišeš sve, zatvori program i obriši folder %APPDATA%\KeyMacro i KeyMacro.exe. To ne utiče na kopije koje si podijelio ili koje su u backupu.
- Od autora nemaš šta tražiti, jer autor nema nijedan tvoj podatak.

## Tvoj izbor

Moraš prihvatiti ovu politiku da bi koristio program. Dok je ne prihvatiš, program ne prati tastaturu ni miš i ništa ne čuva. Ako odbiješ, zatvara se. Ako se kasnije predomisliš, prestani koristiti program i obriši njegove fajlove kako je gore opisano.

## Promjene i kontakt

Ako se ova politika promijeni, nova verzija programa će ponovo tražiti da je prihvatiš. Pitanja možeš postaviti na github.com/Zijo05/key-macro pod Issues. Issues su javni, pa u njih ne upisuj privatne podatke.
