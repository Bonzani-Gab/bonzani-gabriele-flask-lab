 Flask è un microframework perché contiene solo il minimo e il resto si aggiunge con pacchetti. Pacchetti del lab: flask per il server e le route, flask-cors per aggiungere l'header CORS, pandas per leggere il CSV.
 subscribe() fa partire la richiesta, il browser la invia a Flask , Flask risponde  , il browser controlla l'header CORS , se è presente, la risposta arriva ad Angular, che esegue next
 Con la proprietà semplice Angular non sa che il valore è cambiato, quindi la pagina resta ferma .
 Il server ha risposto correttamente, ma senza header  quindi il browser ha bloccato la risposta. 
 La 5000 deve essere Public perché il codice Angular la chiama da un'altra origine, e GitHub rifiuterebbe richieste senza accesso. La 4200 la apri su GitHub, quindi può restare Private.
 Un solo punto da modificare se l'indirizzo cambia.  nel lab 04.02 contenevano la chiave NASA, che è una credenziale.
Per il frontend è comoda perché in JSON diventa un array di oggetti, che Angular legge subito.
 citta deve restare con tutte le righe, mentre cittaFiltrate è un valore derivato da citta e filtro e si ricalcola da solo. Un metodo che modifica citta farebbe perdere le righe originali.
Contiene flask, flask-cors, pandas. Comandi per un compagno dopo aver clonato:
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt