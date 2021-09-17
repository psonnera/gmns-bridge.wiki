Hello,  everyone!

Before we begin with the instructions, we would like to introduce ourselves. We are people like you  who have encountered  diabetes, we are not company that has developed something for money, and we do not claim to have come up with the most ingenious thing in the world. We have gathered two heads and contributed as much as we could.

The main developer of the code is named Yaron Hazai. He is CTO at a software company for which I worked – Georgi Mustakov.

The design layout of the original document is made by Ivan Ivanov from Don't Blink Studio, a friend of the diabetic community.

If someone wants to contribute, please contact Yaron.



## **Create a new subject in Nightscout**



Apri il tuo sito Nightscout e sblocca l’accesso con il lucchetto in alto a destra. Digita l’API Secret quando viene richiesta.

 

[[/images/clip_image002.jpg|ALT TEXT]][[/images/clip_image003.png|ALT TEXT]]

[[/images/clip_image005.jpg|ALT TEXT]]

 

Dal menu a cassettiera in alto a destra, seleziona **Dati Mongo**.

 

[[/images/clip_image006.png|ALT TEXT]][[/images/clip_image007.png|ALT TEXT]]

[/images/clip_image009.jpg|ALT TEXT]]

 

Fai **Aggiungere un nuovo Soggetto**.

 

[[/images/clip_image010.png|ALT TEXT]][[/images/clip_image012.jpg|ALT TEXT]]

 

Inventa un nome e metti **admin** nei ruoli. **Salva**.

 

[[/images/clip_image013.png|ALT TEXT]][[/images/clip_image015.jpg|ALT TEXT]]



 

Compare il tuo gettone d’accesso (token in inglese) che serve a autenticare l’accesso al tuo sito senza usare l’API Secret. Lo userà l’app che manda i dati a Nightscout una volta creata.

 

[[/images/clip_image016.png|ALT TEXT]][[/images/clip_image018.jpg|ALT TEXT]]

 

Se lo clicchi si aprirà la tua pagina Nightscout con un indirizzo come questo sotto:

 

**https://iltuosito.herokuapp.com****/?token=glucomen-7f89a8dc4c58bdf4**

 

La prima parte è l’indirizzo del tuo sito Nightscout

La seconda parte contiene il gettone di accesso

 

Segnati il gettone in un Notepad o scrivilo.

Seguendo il percorso di prima lo puoi comunque sempre ritrovare in Nightscout in Dati Mongo: non cambia.

 

Prosegui sotto con la creazione del tuo account AWS.



 

**Creare un account Amazon Web Services
 
**

Segui il link: https://aws.amazon.com e seleziona **Create an AWS Account** in alto a destra (oppure **Sign up for an AWS Account** sotto).

[[/images/clip_image019.png|ALT TEXT]][[/images/clip_image021.jpg|ALT TEXT]]

[[/images/clip_image022.png|ALT TEXT]][[/images/clip_image024.jpg|ALT TEXT]]

 

Accetta i cookies in basso (**Accept All**) e seleziona la lingua Italiana, in alto a destra.

[[/images/clip_image025.png|ALT TEXT]][[/images/clip_image026.png|ALT TEXT]][[/images/clip_image027.png|ALT TEXT]][[/images/clip_image028.png|ALT TEXT]][[/images/clip_image030.jpg|ALT TEXT]]  [[/images/clip_image032.jpg|ALT TEXT]]

 

Inserisci la tua mail, crea una password robusta (minuscole, maiuscole, numeri, caratteri speciali) e confermala sotto. Inventa un nome per il tuo account. Fai **Continua**. Se te lo chiede copia il codice del controllo di sicurezza per andare avanti.

[[/images/clip_image033.png|ALT TEXT]]**[[/images/clip_image035.jpg|ALT TEXT]]**         **[[/images/clip_image037.jpg|ALT TEXT]]**

 

**Importante: segnati la password: servirà spesso dopo!**

Completa il form di registrazione. Fai **Continua**.

[[/images/clip_image038.png|ALT TEXT]][[/images/clip_image039.png|ALT TEXT]]**[[/images/clip_image041.jpg|ALT TEXT]]**

 

Inserisci una carta di credito per la verifica d’identità. Verrà addebitato un Euro che sarà rimborsato entro 5 giorni. Il servizio che selezioneremmo è interamente GRATUITO. Fai **Verifica e continua**.

[[/images/clip_image042.png|ALT TEXT]][[/images/clip_image043.png|ALT TEXT]][[/images/clip_image045.jpg|ALT TEXT]]

Fatti mandare un SMS per la verifica d’identità. Copia la stringa di sicurezza e fai **Invia SMS**.

[[/images/clip_image046.png|ALT TEXT]][[/images/clip_image048.jpg|ALT TEXT]]

 

Finalmente inserisci il codice ricevuto via SMS e fai **Continua**.

[[/images/clip_image049.png|ALT TEXT]][[/images/clip_image051.jpg|ALT TEXT]]



 

Seleziona il piano GRATUITO. Leggi bene, nel caso la posizione non sia identica a l’immagine sotto.

Fai **Completa la registrazione**

[[/images/clip_image052.png|ALT TEXT]]

​                           NO                

​                    
​    
​    NO                   [[/images/clip_image053.png|ALT TEXT]][[/images/clip_image055.jpg|ALT TEXT]]



 

Vai a **Accedi alla Console di gestione AWS**

[[/images/clip_image056.png|ALT TEXT]][[/images/clip_image058.jpg|ALT TEXT]]

**Creare un servizio Lambda
 
**

Entra nel tuo account come Root, metti la tua mail e fai **Next**. Se richiesto copia il codice di sicurezza per entrare e fai **Submit**.

[[/images/clip_image059.png|ALT TEXT]][[/images/clip_image061.jpg|ALT TEXT]] [[/images/clip_image063.jpg|ALT TEXT]]

 



​                   Lambda                

Una volta entrato nella AWS Management Console, scrivi **lambda** nella riga di ricerca.



[[/images/clip_image065.jpg|ALT TEXT]]

 

Seleziona il servizio Lambda

 



​                                  

[[/images/clip_image067.jpg|ALT TEXT]]





 

Seleziona **Create function**

 



​                                  

[[/images/clip_image069.jpg|ALT TEXT]]



 

Metti un nome (senza importanza) in **Function name** e seleziona **Python 3.6** in **Runtime** (dovrebbe anche funzionare con 3.7 ma non è stato testato). In basso fai **Create Function**.

 

[[/images/clip_image070.png|ALT TEXT]][[/images/clip_image071.png|ALT TEXT]][[/images/clip_image073.jpg|ALT TEXT]]

[[/images/clip_image074.png|ALT TEXT]][[/images/clip_image076.jpg|ALT TEXT]]



 

La pagina seguente si apre, hai creato la tua funzione (è vuota per il momento).

 

[[/images/clip_image078.jpg|ALT TEXT]]

 

Lascia la finestra AWS aperta e naviga sulla pagina https://github.com/yaronkhazai/gmns-bridge.

Apri la cartella **zipped**.

 

[[/images/clip_image079.png|ALT TEXT]][[/images/clip_image081.jpg|ALT TEXT]]

 

Seleziona il file **gmns-bridge.zip**

 

[[/images/clip_image082.png|ALT TEXT]][[/images/clip_image084.jpg|ALT TEXT]]



 

Seleziona **Download**. Il file verrà scaricato nella cartella Download del tuo computer.

 

[[/images/clip_image085.png|ALT TEXT]][[/images/clip_image087.jpg|ALT TEXT]]

 

Adesso torna a la finestra Amazon Web Services che avevi lasciata aperta.
 Scorri giù al paragrafo **Code Source** e in alto a destra fai **Upload from**, seleziona **zip file**.

 

[[/images/clip_image088.png|ALT TEXT]][[/images/clip_image089.png|ALT TEXT]][[/images/clip_image091.jpg|ALT TEXT]]

 

Clicca Upload e seleziona il file **gmns-bridge.zip** scaricato prima (lo trovi in **Downloads**).

 

[[/images/clip_image092.png|ALT TEXT]][[/images/clip_image093.png|ALT TEXT]][[/images/clip_image095.jpg|ALT TEXT]][[/images/clip_image097.jpg|ALT TEXT]]

 

|      |                                         |                                         |      |
| ---- | --------------------------------------- | --------------------------------------- | ---- |
|      | [[/images/clip_image098.png\|ALT TEXT]] |                                         |      |
|      |                                         |                                         |      |
|      |                                         | [[/images/clip_image099.png\|ALT TEXT]] |      |


 





Fai **Save** e aspetta che l’upload finisca.

 

[[/images/clip_image100.png|ALT TEXT]][[/images/clip_image102.jpg|ALT TEXT]]
 

Nella parte sinistra, apri la cartella **config** e fai un doppio clic sul file **config.yaml** per editare la configurazione.

 

[[/images/clip_image103.png|ALT TEXT]][[/images/clip_image105.jpg|ALT TEXT]][[/images/clip_image106.png|ALT TEXT]][[/images/clip_image107.png|ALT TEXT]][[/images/clip_image109.jpg|ALT TEXT]]

 

 

 

Modifica le righe seguente con i tuoi dati personali:

 

**glucologweb:**

 **username:** *metti qua la tua mail o il nome utente GlucoLogWeb*

 **password:** *la password GlucoLogWeb*

 **timeZoneOffset: UTC**

 **loginURL: https://www.glucologweb.com/login-tz**

 **dataURL: https://www.glucologweb.com/cgm/getDayGraphData/**

 **units: mg/dl (oppure mmol/l)**

 

**nightscout:**

 **URL:** *il tuo sito Nightscout **https://nomesito.herokuapp.com*** ***senza / a la fine\***

 **token:** *il gettone Nightscout definito prima*



 

Una volta completate le modifiche, dovrebbe somigliare a l’esempio sotto, fai **Deploy**.

 

[[/images/clip_image110.png|ALT TEXT]][[/images/clip_image112.jpg|ALT TEXT]]

 

Se il deployment va a buon fine lo vedrai con il messaggio in verde Changes deployed. Se non funziona, prova a uscire e rientrare in AWS per rifare il login.

 

[[/images/clip_image113.png|ALT TEXT]][[/images/clip_image115.jpg|ALT TEXT]]

 

Aggiungi un trigger: lo script che manda i dati a Nightscout l’abbiamo creato, ma deve risvegliarsi ogni minuto. Vai in **+ Add trigger**

 

[[/images/clip_image116.png|ALT TEXT]][[/images/clip_image118.jpg|ALT TEXT]]

 

Scrivi **event** nella barra di ricerca e seleziona **EventBridge (CloudWatch Events)**

 

[[/images/clip_image119.png|ALT TEXT]][[/images/clip_image121.jpg|ALT TEXT]]

La schermata di creazione si apre come sotto. Cambia **Rule** a **Create New Rule**.

 

[[/images/clip_image122.png|ALT TEXT]][[/images/clip_image123.png|ALT TEXT]][[/images/clip_image125.jpg|ALT TEXT]]

 

Dai un nome a questa nuova “regola” (**Rule**) non è importante. Sotto per esempio: **Aggiorna**

 

[[/images/clip_image126.png|ALT TEXT]][[/images/clip_image127.png|ALT TEXT]][[/images/clip_image129.jpg|ALT TEXT]]

 

 



 

Il tipo di regola (**Rule type**) deve essere **Schedule expression**

L’espressione deve essere digitata esattamente come nell’esempio sotto: **rate(1 minute)**

Non c’è spazio dopo rate, se non è giusto viene indicata in rosso.

Una volta fatto, fai Add. 

 

[[/images/clip_image130.png|ALT TEXT]][[/images/clip_image131.png|ALT TEXT]][[/images/clip_image132.png|ALT TEXT]][[/images/clip_image133.png|ALT TEXT]][[/images/clip_image135.jpg|ALT TEXT]]

 

Fatto!

Adesso apri il tuo sito Nightscout, dovrebbero arrivare le letture quando ci sono in GlucoLogWeb

 

 

 
