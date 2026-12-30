# Sito di Fanny Evola

Sito statico: basta caricarlo, non c'è nulla da compilare.

## Metterlo online con GitHub Pages
1. Crea un nuovo repository pubblico, per esempio `fannyevola`, con ramo `main`.
2. **Add file > Upload files**: trascina il *contenuto* di questa cartella, non la cartella stessa.
3. Controlla che ci sia anche `.pages.yml`. Se manca, crealo con **Add file > Create new file** e incolla il testo. Sul Mac i file che iniziano con il punto si vedono con Cmd + Maiusc + punto.
4. **Settings > Pages > Deploy from a branch**, scegli `main` e `/ (root)`, poi **Save**.
5. Dopo qualche minuto il sito è su `https://TUO-NOME-UTENTE.github.io/fannyevola/`.

## Prima cosa da fare
Apri `content/contatti.json` (oppure l'area riservata) e scrivi email e WhatsApp. Finché sono vuoti, il modulo permette solo di copiare il messaggio.

## Area riservata
Il link in fondo al sito apre Pages CMS sul repository giusto. La prima volta autorizza Pages CMS ad accedere al repository. Con un dominio tuo, scrivi in "Indirizzo area riservata": `https://app.pagescms.org/github/NOME-UTENTE/REPOSITORY/main`.

## File
- `index.html`: pagina, grafica e funzioni
- `content/`: testi, progetti, pacchetti e contatti
- `fonts/`: caratteri con le loro licenze
- `.pages.yml`: campi dell'area riservata
