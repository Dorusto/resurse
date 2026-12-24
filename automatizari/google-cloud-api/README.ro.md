# Cum îți legi uneltele de contul Google, de la zero

> 🇬🇧 [English](README.md) | 🇷🇴 Română

n8n, un agent AI sau scriptul tău pot să citească un tabel din Google Sheets, să pună un eveniment în calendar sau să urce un clip pe YouTube. Înainte de asta, Google trebuie să știe ce aplicație cere acces și ce îi dai voie să facă. Asta pregătesc pașii de mai jos.

Îi faci o singură dată pe proiect. Eu i-am făcut pe 24 decembrie 2026, ca să urc clipuri pe YouTube de pe PC cu [yt-pipeline](https://github.com/Dorusto/yt-pipeline). Google mai mută butoanele din când în când, deci la tine ecranele pot arăta puțin altfel.

**Ce ai la final:** un proiect în Google Cloud, API-urile de care ai nevoie pornite și un client ID cu un secret, pe care le dai uneltei tale.

**Ce îți trebuie:** un cont Google. Eu nu am avut nevoie de card sau de perioada de probă.

## 1. Creezi proiectul

1. Deschizi <https://console.cloud.google.com/projectcreate> cu contul Google pe care vrei să-l legi.
2. Scrii un nume la **Project name** și apeși **Create**.
3. Selectezi proiectul nou în bara de sus. La fiecare pas de mai jos verifici că e tot el.

## 2. Pornești API-urile de care ai nevoie

Un API e ușa prin care un program vorbește cu un serviciu Google. Fiecare serviciu o are pe a lui. Le deschizi pe cele care îți trebuie și apeși **Enable**:

| Serviciu | Pagina |
|:--|:--|
| YouTube | [YouTube Data API v3](https://console.cloud.google.com/apis/library/youtube.googleapis.com) |
| Sheets | [Google Sheets API](https://console.cloud.google.com/apis/library/sheets.googleapis.com) |
| Drive | [Google Drive API](https://console.cloud.google.com/apis/library/drive.googleapis.com) |
| Calendar | [Google Calendar API](https://console.cloud.google.com/apis/library/calendar-json.googleapis.com) |
| Gmail | [Gmail API](https://console.cloud.google.com/apis/library/gmail.googleapis.com) |

Dacă Google îți propune aici **Create credentials**, sari peste. Asta faci la pasul 5.

## 3. Pregătești ecranul de login

E ecranul pe care îl vezi când unealta ta cere acces. Google îi spune „Google Auth Platform”, iar în ghidurile mai vechi apare ca „OAuth consent screen”.

1. Deschizi <https://console.cloud.google.com/auth/branding> și apeși **Get started**.
2. **App Information:** scrii un nume și alegi adresa ta de email.
3. **Audience:** alegi **External**.
4. **Contact Information:** scrii adresa ta de email.
5. **Finish:** accepți politica, apoi apeși **Continue** și **Create**.
6. Deschizi <https://console.cloud.google.com/auth/audience>, mergi la **Test users**, apeși **Add users** și adaugi adresa contului tău Google.

## 4. Scapi de login-ul care expiră la 7 zile

O aplicație nouă pornește în modul „Testing”, iar acolo Google oprește login-ul [după 7 zile](https://developers.google.com/identity/protocols/oauth2). Soluția e modul **In production**:

1. În pagina [Branding](https://console.cloud.google.com/auth/branding) completezi cele trei linkuri de la **App domain**: pagina principală, politica de confidențialitate și termenii. Eu nu am putut apăsa butonul următor fără ele. Am pus pagini de pe site-ul meu.
2. Lași logo-ul gol. Cu logo, Google îți cere să trimiți aplicația la verificare.
3. Salvezi, deschizi pagina [Audience](https://console.cloud.google.com/auth/audience) și apeși **Publish app**.
4. Verifici că statusul e **In production**. Dacă unealta ta era deja conectată, o conectezi încă o dată.

„Publish” nu îți face publice datele sau clipurile. Înseamnă că aplicația nu mai e limitată la test userii tăi. O aplicație cu mai puțin de 100 de utilizatori [poate fi folosită fără verificare](https://support.google.com/cloud/answer/13464323), dar Google te poate avertiza la login că nu e verificată. Mergi mai departe doar dacă e aplicația ta.

Poți sări peste pasul ăsta și rămâne în „Testing”, dacă nu te deranjează să te loghezi în fiecare săptămână. Te întorci oricând cu **Back to testing**, din aceeași pagină.

## 5. Creezi cheia pentru unealta ta

1. Deschizi <https://console.cloud.google.com/auth/clients> și apeși **Create client**.
2. Alegi **Web application** și scrii un nume, de exemplu numele uneltei.
3. La **Authorized redirect URIs** apeși **Add URI** și lipești adresa pe care ți-o dă unealta ta. Acolo te trimite Google înapoi după login, deci trebuie să fie identică, literă cu literă:
   - **n8n:** copiezi „OAuth Redirect URL” din fereastra credențialei Google din n8n;
   - **youtubeuploader**, folosit de yt-pipeline: `http://localhost:8080/oauth2callback`;
   - **altă unealtă:** cauți „redirect URI” sau „callback URL” în documentația ei.
4. Apeși **Create**.
5. **Înainte să închizi fereastra**, descarci fișierul JSON sau copiezi client ID-ul și secretul. Google arată secretul complet [o singură dată](https://support.google.com/cloud/answer/15549257).

## 6. Conectezi unealta

Îi dai uneltei client ID-ul și secretul sau fișierul JSON, apoi te loghezi cu Google când îți cere. Citește lista de permisiuni înainte să accepți.

Secretul se păstrează ca o parolă: nu într-un repo public, nu într-un chat, nu într-o captură de ecran. Pe Linux, fișierul meu poate fi citit doar de mine:

```bash
chmod 600 client_secrets.json
```

## Dacă nu merge

| Ce vezi | Ce verifici |
|:--|:--|
| `redirect_uri_mismatch` | Adresa de la pasul 5 nu e identică cu cea folosită de unealtă. O schimbare poate dura de la 5 minute la câteva ore. |
| Login-ul se oprește după 7 zile | Aplicația e încă în „Testing” sau te-ai logat înainte de pasul 4. Te loghezi încă o dată. |
| API-ul nu e activat | API-ul de la pasul 2 e oprit sau e pornit în alt proiect. |
| Ai pierdut secretul | Adaugi unul nou din pagina clientului, apoi îl dezactivezi pe cel vechi. |

Accesul unei unelte se retrage din <https://myaccount.google.com/permissions>.
