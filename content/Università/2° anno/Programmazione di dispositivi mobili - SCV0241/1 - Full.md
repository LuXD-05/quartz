# Lezione 1

### KMM

KMM (Kotlin Multiplatform Mobile) = SDK x sviluppo di app cross-platform (codice uguale tra android e iOS).

(get/set autogestiti al contrario di java?)

#### Layering patterns

MVC = obsoleto in quanto le activity diventano sia view sia controller (diventando enormi e difficili da testare).

MVP = legacy, separa bene le logiche ma richiede molto codice *boilerplate* e non è molto compatibile con il lifecycle di android.

MVVM = standard, gestisce perfettamente rotazioni di schermo e dati asincroni.

![381](https://i.imgur.com/Us20Z9E.png)

##### MVC

In MVC, activity/fragment spesso diventavano ***god objects*** contenenti tutto (codici di model, view e controller) ed il problema tipico era che i dati andavano salvati manualmente anche per una rotazione dello schermo:

![476](https://i.imgur.com/yoRfXVx.png)

##### MVVM

MVVM è l'architettura di base x Jetpack con `UIState` (classe contenente lo **stato** della schermata) e `UIEvent` (classe **evento** x gestire le interazioni dell'utente con l'app). 

Questo pattern separa i dati (model) dalle schermate (view) e li interconnette attraverso la logica applicativa (viewmodel)

#### Android studio

Android studio è l'IDE x programmare app android e contiene anche l'android SDK (che include: debugger, librerie, emulatore mobile, ecc...) e degli strumenti come ADB (android debug bridge, che permette di runnare comandi su un android connesso).

##### Gradle

Android studio fa uso di Gradle, un *build automation system*, che permette di automatizzare e gestire la fase di build delle app (compilazione di codice e risorse, packaging in un APK testabile, deploy, signing...); e fa uso di un linguaggio specifico nei suoi files basato su Groovy (linguaggio x OOP x la JVM) invece di XML.

###### Build

Per la fase di build, il progetto è reso un APK, poi il compilatore converte il codice in files DEX, il *packager* combina questi e le risorse nell'APK e poi lo firma:

![296](https://i.imgur.com/jicrilJ.png)

![](https://i.imgur.com/5XpHgor.png)

> [!info] Manifest
> Negli APK c'è il file `AndroidManifest.xml` che contiene: il nome del package java, i componenti che ne fanno parte (activities, services...), permessi...

#### Convenzioni

![484](https://i.imgur.com/SyjzRgJ.png)

![487](https://i.imgur.com/LHox0eR.png)

### Kotlin

Kotlin è un linguaggio staticamente tipizzato (variabili devono essere tipizzate in dichiarazione e non ci sono conversioni implicite dinamiche) x android (con altre versioni x la JVM, javascript e piattaforme native).

> [!info] CLI
> Per compilare un file si usa `kotlinc [file].kt` e per eseguirlo si usa `kotlin [file]`.

##### Datatypes

I ***literals*** di kotlin sono i seguenti:

![843](https://i.imgur.com/LB1CiCd.png)

La *type inference* del linguaggio permette l'autodeterminazione dei tipi se viene assegnato un valore alla variabile in dichiarazione; in ogni caso il tipo si dichiara cosi: `val variabile: Tipo`.

(In più i char non possono essere usati come numeri, ma le stringhe possono essere accedute e iterate come se fossero degli array).

##### Variabili

In kotlin <u>ogni tipo è un oggetto</u> (non ci sono tipi primitivi come in Java) e le variabili possono essere dichiarate in 2 modi:

- `val`: indica che la variabile è **immutabile** e non è possibile riassegnarvi un valore con "=" (diverso da `const`, il cui valore è calcolato a *compile-time* e non a *runtime*).
- `var`: indica che la variabile è **mutabile** (usarla meno di `val` e solamente se la variabile <u>deve</u> cambiare x forza).

###### Stringhe

Come in Java, qui possono anche essere usate come array con degli ***iterators***:

![295](https://i.imgur.com/XTlzwlJ.png)

Accedute con l'***indexing operator***: `string[index]` e anche interpolate:

![483](https://i.imgur.com/jbFZyqv.png)

###### Array

Gli array in kotlin non si creano con `[]`, ma con vari altri modi, quali `arrayOf()`, `arrayOfNulls()` e il costruttore `Array()`:

![434](https://i.imgur.com/OEH3jCw.png)

###### Null safety

Per la gestione dei valori `null` e la prevenzione di `NullPointerException` ci sono 4 operatori:

- `?`: dopo un tipo (come `String?`) indica che quel campo accetta valori di quel tipo e anche valori `null`,
- `?.`: accesso ad una proprietà di un oggetto ritorna `null` se non esiste,
- `?:`: (*Elvis operator*) se il valore dell'espressione a sinistra è `null`, usa l'espressione a destra,
- `!!`: (*not null assertion*) tratta la variabile a cui è affisso come `not-null` (se lo è però eccezione).

##### Altri costrutti

###### When

Kotlin al posto di `switch` ha `when`, che è simile e non ha bisogno di `break`:

![377](https://i.imgur.com/xOY2EFK.png)

###### Ranges

Quando si lavora con numeri (e altro) in dei cicli, si possono usare i ***ranges***, tipi che rappresentano una progressione lineare di tipi e si costruiscono o con `rangeTo()`, oppure con il corrispondente operatore `..`.

![318](https://i.imgur.com/iwSqufW.png)

> [!important] `in`
> Dalla foto precedente si nota la keyword `in`, che si può usare sia come `.contains()` sia per ciclare all'interno di un range/lista/mappa...
> ```kotlin
> // contains use
> if (x in list) { /* ... */ }
> // loop use
> for (item in list) { /* ... */ }
> ```

#### Classi

Classi dichiarate uguali a Java solo che i parametri della firma del costruttore (e dei metodi in generale) sono da dichiarare con `var`/`val` (oltre a nome e tipo).

###### Costruttori

Il costruttore **primario**:

![631](https://i.imgur.com/eGSlCZG.png)

Il costruttore **secondario** (e seguenti):

![706](https://i.imgur.com/7p5yMZW.png)

I blocchi `init` sono dei semplici blocchi eseguiti <u>dopo il costruttore primario / inizializzazione proprietà</u> nell'ordine in cui compaiono nella classe:

![247](https://i.imgur.com/Bm8y0hc.png)

##### Classi astratte

Le classi astratte possono avere **stato** (variabili d'istanza), metodi concreti e metodi astratti (questi ultimi vanno x forza implementati nelle sottoclassi):

![320](https://i.imgur.com/54S8e3O.png)

###### Ereditarietà

![570](https://i.imgur.com/Rcw6vw7.png)

##### Interfacce

Le interfacce differiscono dalle classi astratte solo per il fatto che <u>non possono salvare stati</u>, mentre possono contenere dichiarazioni di proprietà/metodi astratti e implementazioni di tali proprietà/metodi (x le proprietà sono getters e setters):

![208](https://i.imgur.com/fFYIlti.png)

#### Programmazione funzionale

Kotlin dispone di costrutti di programmazione funzionale (stile dove le funzioni sono trattate come valori).

##### Lambda

Una ***lambda*** è una **funzione senza nome** e si fa con l'operatore `->`, che <u>separa parametri e corpo</u> della funzione nelle `{}` salvabile in variabili o passabile come valore:

![563](https://i.imgur.com/SuYdKIE.png)

La sintassi sopra è <u>ridondante</u> (tipi dichiarati 2 volte), di solito i <u>tipi dei parametri</u> si definiscono prima dell'"=" (per chiarezza e per evitare eventuali problemi legati alla *type inference* di Kotlin x il valore di ritorno in casi più complessi), ma vanno bene anche <u>dopo di esso</u>.

Il valore di ritorno in una *lambda* è sempre l'espressione finale di essa (o del branch di essa che viene eseguito), <u>senza</u> `return`:

![297](https://i.imgur.com/XMgLK10.png)

> [!info] Altro
> Le lambda (tipo in metodi che agiscono su ogni elemento di una collezione) permettono di nominare la variabile iteratore come si vuole dandole il nome desiderato prima di `->`:
> ```kotlin
> val nums = list.filter { x -> x >= 0 }
> ```
> Altrimenti di default si usa `it` (usabile anche senza `->`):
> ```kotlin
> val nums = list.filter { it >= 0 }
> ```

###### Metodi principali

I metodi principali che fanno uso di lambda sono:

- `filter`: filtra la collezione originale mantenendo solo gli elementi che rispettano la condizione nella lambda,
- `map`: modifica ogni elemento della condizione in base ad una certa operazione di trasformazione,
- `forEach`: esegue l'azione specificata nella lambda per ogni elemento della collezione su cui è chiamata (non ritorna niente),
- `reduce`: aggrega tutti gli elementi della lista in base ad una funzione di accumulazione (vedi esempio).

> [!example] Esempio
> ```kotlin
> val sum = nums.reduce { acc, x -> acc + x }
> ```

###### Funzioni anonime

Le funzioni anonime differiscono dalle lambda solo per l'uso delle keyword `fun` e `return`, ma del resto sono sostanzialmente identiche:

![335](https://i.imgur.com/vXh1YfB.png)

##### Higher order functions

Queste sono semplicemente funzioni che ne ricevono altre come parametri (delle lambda parametri se ne definiscono solo i tipi come segue):

![425](https://i.imgur.com/R0dIxcW.png)

Nell'immagine sopra viene usata una ***trailing lambda***, ovvero viene <u>definita la funzione parametro subito fuori dalla chiamata del metodo</u>, ma può anche essere chiamata all'interno di essa:

```kotlin
// Identiche
val result = calcola(1,2) {x, y -> x + y}
val result = calcola(1,2, {x, y -> x + y})
```

Se invece è già definito un metodo i cui <u>parametri corrispondono a quelli della funzione parametro</u>, allora è possibile invocarla nella chiamata con l'operatore `::`:

![546](https://i.imgur.com/sUrY3LY.png)

> [!info] Nota
> La *trailing lambda* si usa <u>solo</u> per l'ultima funzione parametro del metodo.
> In caso di <u>+ funzioni parametro</u>, le altre vanno definite <u>dentro</u> le `()` di chiamata del metodo:
> ![](https://i.imgur.com/zECPgKE.png)

##### Operator overloading

Se si vogliono usare degli operatori tipo `+` tra classi complesse, al loro interno è possibile eseguire l'*overload* del comportamento dell'operatore `+` con la keyword `operator`:

![600](https://i.imgur.com/fZQx86H.png)

### Android

Le app android cono composte dalla UI (activities, views, intents...) e da logica e dati (services, content providers, broadcast receivers); quelle moderne fanno uso di `ViewModel` (invece di activities), `WorkManager` (invece di services) e `Room` (al posto di SQLiteDatabase) per semplificazione e ottimizzazione.

###### ART

ART (*Android RunTime*) è come il java runtime ma runna i file `.dex` degli apk sui dispositivi android eseguendoli più velocemente (però richiede + tempo di installazione e storage):

![473](https://i.imgur.com/HIr953a.png)

#### Componenti

##### Activity

Una ***activity*** è una singola schermata della UI e gestisce il *lifecycle* dell'app. Queste vengono distrutte e ricreate (<u>perdendo il proprio stato</u>) da android in certe situazioni: 1) ruotando lo schermo, 2) cambiando lingua/configurazione del dispositivo e 3) premendo i tasti `back` o `home`.

> [!info] ViewModel
> Un ***ViewModel*** è un componente proprio del pattern MVVM e permette di conservare i dati della UI separandoli dalla activity, facendo in modo che sopravvivano attraverso le distruzioni e le ricostruzioni della UI performate da android:
> ![](https://i.imgur.com/HzJ4WKG.png)

###### Fragment

I ***fragment*** sono <u>porzioni</u> di UI in un'*activity* ma sono gestiti in modo diverso e sono fondamentali per la gestione dell'interfaccia, modularizzandola e permettendo un miglior controllo della navigazione oltre che al supporto di layout complessi dispositivi di dimensioni diverse (per esempio, UI diverse tra telefoni e tablet):

![632](https://i.imgur.com/T61ZCoJ.png)

L'ART rileva le dimensioni dello schermo (pixel) e permette l'aggiunta di altre view per supportare diversi layout:

![282](https://i.imgur.com/DVdoHlP.png)

##### Service

Un ***service*** è un processo che viene eseguito <u>in background</u> <u>senza</u> una <u>UI</u> usato per eseguire compiti particolari o lunghi che potrebbero dare problemi alla UI (tipo per query su database, ascoltare musica, operazioni I/O, che se fatte sul *main thread* potrebbero bloccare l'app).

![560](https://i.imgur.com/OHtTtsH.png)

Qui:

- `onStartCommand()`: viene eseguito quando viene avviato il *service* e ritorna un `int` specifico secondo il quale android decide se e come ricreare il service in caso venga fermato:

  ![510](https://i.imgur.com/Cd3fIHf.png)

- `onBind()`: ritorna `null` (o non definita) se il *service* avviato NON è un ***bound service*** (ovvero un servizio che deve ritornare dei dati al chiamante).

> [!info] Nota
> Le istanze di classi che ereditano da `Service` vanno chiamate attraverso un'**intent** come per le activity, solamente che si usa `startService(intent)` per esse:
> ```kotlin
> // ...
> val intent = Intent(this, MyService::class.java)
> startService(intent)
> ```

###### WorkManager

Ora invece dei *services* Google raccomanda l'uso di ***WorkManager***, che permette di eseguire operazioni in background che vanno completate in modo <u>affidabile</u> (quindi anche se l'app viene chiusa, il dispositivo viene riavviato o il sistema decide di posticiparne l'esecuzione per motivi di batteria o rete):

![315](https://i.imgur.com/7JzIAfX.png)

##### Content provider

Un ***content provider*** è un componente che gestisce l'accesso a un set condiviso di dati, mettendo a disposizione delle operazioni CRUD (`query()`, `insert()`, `update()`, `delete()`) per permettere a varie app di interagirvi:

![](https://i.imgur.com/oMN22LX.png)

Un esempio è la **rubrica**, un *content provider* di sistema attraverso la quale le app possono gestire i <u>contatti</u>.

##### Broadcast receiver

Un ***broadcast receiver*** è un componente che permette ad un'app di ascoltare <u>eventi di sistema</u> (lanciati in broadcast a tutti i *receivers*). Esempio:

```kotlin
class BatteryReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        if (intent.action == Intent.ACTION_POWER_CONNECTED)
            println("Il telefono è in carica!")
    }
}
```

#### Stacks

##### Backstack

Il ***backstack*** è una <u>pila</u> navigabile in cui sono salvate le activities di una app. Quando si apre una nuova activity essa viene aggiunta al backstack e rimossa quando si esce da tale schermata.

##### Task stack

Una ***task*** è una **sequenza di activities** (anche di app diverse) aperte cronologicamente per fare qualcosa. Ogni task contiene quindi un backstack di activities di una (o più) app e sono salvate nel ***task stack*** (accessibile dal quadratino della bottom bar o con swipe verso l'alto).

### Activities

Una app android richiede almeno 1 *activity*, un file di *layout* e un *manifest*. Le *activities* possono essere lanciate in 2 modi:

\- All'avvio dell'app: se una activity è contrassegnata come `launchable` nel manifest,

\- `Intent`: da un'*activity* si crea un ***intent*** che permette il passaggio ad un'altra *activity*.

```xml
<!-- Launchable (nel manifest) -->
<application ...>
    <activity 
        android:name=".MainActivity"
        android:exported="true">
        <!-- (vedi Manifest -> Intenf filter) -->
    </activity>
</application>
```

```kotlin
// Intent
fun newIntent() {
	// Crea l'intent
	val intent = Intent(this, ExampleActivity::class.java)
	// Avvia l'activity
	startActivity(intent)
}
```

##### Manifest

Il manifest si apre con il tag `<manifest>` e ne ha dentro altri, tra cui `<application>` che contiene `<activity>`, `<service>`...

###### Intent filter

I tag `<intent-filter>` si trovano all'interno degli `<activity>` nel manifest e:

```xml
<intent-filter>
	<!-- Indica che è l'entry point () -->
    <action android:name="android.intent.action.MAIN" />
	<!-- Indica di creare l'icona dell'app nella home -->
    <category android:name="android.intent.category.LAUNCHER" />
</intent-filter>
```

Questi specifici sono x la `MainActivity` di base; e se rimossi, l'app compila e può essere installata, ma non è avviabile dal launcher (ovvero dall'icona dell'app nella home).

###### Label

Il tag `android:label="..."` se modificato ed è in:

- `<application>`: cambia il nome dell'app nel launcher (home),
- `<activity>`: cambia il nome dell'activity nella barra del titolo.

###### Riferimenti

Nel manifest ci sono dei riferimenti fatti con `@`, se per esempio in `android:icon="@mipmap/...` gli do un riferimento ad una risorsa <u>inesistente</u>, **l'app non compila** (per riferimento a risorsa inesistente).

#### Intents

Gli ***intent*** sono degli "oggetti" che android usa per far comunicare i [[#Componenti|componenti]] di 1 (o più) app fra loro; e contengono l'azione richiesta + eventuali dati. Ne esistono di 2 tipi:

###### Espliciti

Gli intent espliciti indicano al sistema il nome esatto del componente da aprire e sono usati principalmente per navigare tra le activity:

```kotlin
val intent = Intent(this, ExampleActivity::class.java)
intent.putExtra("id", 1) // aggiunta di dati extra da passare all'intent
startActivity(intent)
```

###### Impliciti

Gli intent impliciti invece specificano la propria azione e il target di tale intent:

```kotlin
// Esempio mostra pagina web
val intent = Intent(Intent.ACTION_VIEW, Uri.parse("http://www.sito.it"))
startActivity(intent)
```

##### Flags

Solitamente si apre una nuova activity (nella stessa task) così:

```kotlin
val intent = Intent(this, NewActivity::class.java)
startActivity(intent)
```

Ci sono però delle flag che si possono aggiungere agli intent:

```kotlin
val intent = Intent(this, NewActivity::class.java)
intent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
intent.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TASK)
startActivity(intent)
```

Quindi:

- `FLAG_ACTIVITY_CLEAR_TASK`: viene svuotato (ed eliminato?) il task precedente (legato all'activity avviata?) delle activity che vi erano contenute (prima dia avviare la nuova activity).
- `FLAG_ACTIVITY_NEW_TASK`: indica che l'activity dell'intent diventerà l'activity iniziale (root) di una nuova task; usando solo questo flag, gli altri task persisteranno con le proprie activity.

> [!info] Nota
> Tali flag possono anche essere usate congiuntamente (come nell'esempio) per creare un <u>nuovo task unico per l'app con activity iniziale quella dell'intent</u>.
> In tale caso, cliccando il tasto `back` dopo che si ha avviato un'activity con tali flag, non si tornerà alle activity precedenti (siccome il vecchio task è stato svuotato), bensì alla schermata precedente del sistema (tipo `home` o un'altra app).

#### Activity callbacks

Prima, quando si voleva ottenere un valore di ritorno dopo aver avviato una activity, si usava `startActivityForResult(intent)` che però riceveva la callback in 1 unica funzione `onActivityResult()` e se si avviavano più activity bisognava filtrare in tale metodo le callback di tutte le activity avviate (e altri problemi).

##### Activity Result API

Con questa API è stato introdotto un metodo migliore per gestire tali situazioni, che prevede:

```kotlin
class MainActivity : AppCompatActivity {
	// 1) Creazione istanza del launcher (T = tipo dati passati)
	private val launcher: ActivityResultLauncher<T> = registerForActivityResult(
		// 1.1) Passo un "contract" come parametro (definisce input e output della comunicazione)
		ActivityResultContracts.StartActivityForResult()
	) { result -> 
		// 4) Estraggo dati ripassati da callback
		if (result.resultCode == Activity.RESULT_OK) {
            val res = result.data?.getStringExtra("id")
	        // Processa risultato di callback...
        }
	}
	
	override fun onCreate(savedInstanceState: Bundle?) {
		//...
		btn.setOnClickListener {
			// 2) Avvia l'activity con launcher
			val intent = Intent(this, NewActivity::class.java)
			intent.putExtra("id", "Insert id:")
			launcher.launch(intent)
		}
	}
}

class NewActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        //...
		// Prende i dati passati dall'activity chiamante
        val request = intent.getStringExtra("id")
        // ...

        btn.setOnClickListener {
            // 3) Crea l'intent di ritorno coi dati da ritornare
            val returnIntent = Intent()
            returnIntent.putExtra("id", "...")
            // 3.1) Imposta risultato a RESULT_OK
            setResult(Activity.RESULT_OK, returnIntent)
            finish()
        }
    }
}
```

Esempio media:

![694](https://i.imgur.com/N3IOeKW.png)

> [!warning] Attenzione
> Se `registerForActivityResult()` fosse chiamato all'interno di un bottone (quindi <u>non durante la fase di creazione dell'activity</u>), si avrebbe un errore di lifecycle (`IllegalStateException`) in quanto android richiede che tale metodo sia chiamato prima che l'activity vada in stato `STARTED` (non si può registrare una callback per un'activity il cui lifecycle è già iniziato, perché se app messa in background e ripristinata non è garantito il funzionamento della callback).

###### Contracts

I contratti della classe `ActivityResultContracts` definiscono i dati che verranno passati durante la comunicazione delle activity, tipo:

- `".StartActivityForResult()`: per activity generiche create dal dev, qui `launch()` avrà come parametro un `intent` dal quale si otterranno i dati con `getStringExtra(...)` o metodi simili,
- `".GetContent()`: per scegliere un file dalla memoria interna del dispositivo, questo è generale per qualsiasi tipo di file ma il risultato è filtrabile con una stringa rappresentante un ***MIME type*** come parametro del metodo `launch("...")` di ritorno.

> [!bug] Nota
> Nell'esempio iniziale in `NewActivity` si prende un `intent` che sembra spuntare dal nulla; ed a proposito i grandi esperti dicono questo:
> ![](https://i.imgur.com/i1wSjdw.png)

#### Lifecycle

Un'_activity_ può avere diversi stati, ognuno dei quali invoca delle ***callback***.

![](https://i.imgur.com/JtzTaW0.png)

Quindi:

- `Running`: l'activity è in ***foreground*** ed ha il focus utente,
- `Paused`: un'altra activity è in *foreground* e ha focus, ma quella in questione è <u>ancora visibile</u>,
- `Stopped`: l'activity è completamente oscurata da un'altra ed è in ***background***,
- `Destroyed`: l'activity è distrutta.

##### Lifecycle callbacks

###### Avvio

Quando un'activity passa da `new` a `running`, vengono chiamati 3 metodi:

1) `onCreate()`: l'activity viene creata (eseguito `setContentView()` x il layout).
2) `onStart()`: l'activity diventa visibile.
3) `onResume()`: l'activity passa in *foreground* e ottiene il focus (diventa la destinataria di tutti gli input dell'utente).

###### Chiusura

Quando un'activity deve essere chiusa/distrutta, si chiamano 3 metodi:

1) `onPause()`: notifica che l'utente ha cessato le interazioni con l'activity (multi-window mode o se si apre un dialog).
2) `onStop()`: l'activity non è più visibile (cambio app da task manager).
3) `onDestroy()`: l'activity viene distrutta prima di essere ***garbage collected***.

###### Rotazione schermo

Quando viene ruotato lo schermo, android distrugge e ricrea interamente l'activity, chiamando in ordine:

`onPause -> onStop -> onDestroy -> onCreate -> onStart -> onResume`.

Ci sono poi altre 2 callback usate x il salvataggio di piccole parti di stato in memoria:

```kotlin
// Salva i dati in un Bundle prima di onDestroy()
override fun onSaveInstanceState(outState: Bundle) {
    super.onSaveInstanceState(outState)
    outState.putString("key", "...")
}
// Recupera i dati dal Bundle dopo la ricreazione (onCreate()) se il Bundle != null
override fun onRestoreInstanceState(savedInstanceState: Bundle?) {
    super.onRestoreInstanceState(savedInstanceState)
    val v = savedInstanceState?.getString("key")
}
```

### Risorse

Formula pixel:

$$px = dp \cdot \dfrac{dpi}{160}$$

I **dp** (*density pixel*) sono un'unità di misura <u>indipendente dai dpi degli schermi</u> (ovvero dalla densità o il n° di pixel di tali schermi); questo significa che per qualsiasi grandezza di schermo, i dp mostreranno dimensioni visivamente simili (<u>usarli x margini e dimensioni coponenti</u>).

Gli **sp** (*scale pixel*) invece sono la stessa cosa ma scalati anche in base alle preferenze di font size dell'utente (<u>quindi usarli x testo</u>).

###### Density buckets

Dato che ci sono varie densità di pixel tra i vari dispositivi android, sono stati creati dei range di dpi x adattarsi ad ogni dimensione di schermo chiamati ***density buckets***:

![](https://i.imgur.com/kd0ZEi4.png)

##### Stili

In `res/values/styles` è possibile definire degli stili personalizzati x gli elementi xml. Uno style è tipo:

```xml
<resources>
    <style name="MyStyle">
		<item name="android:textColor">#000000</item>
		<item name="android:textSize">16sp</item>
	</style>
	<!-- Il seguente eredita da MyStyle (ridefinisce proprietà) -->
    <style name="MySubStyle" parent="MyStyle">
        <item name="android:textSize">14sp</item>
    </style>
</resources>
```

E lo si applica ad un elemento (compatibile) così:

```xml
<EditText
android:id="@+id/etText"
style="@style/MySubStyle" />
```

##### Temi

Anche essi definiti in `res/values/styles`, si applicano nel manifest per `<application>` o per singole `<activity>` con la proprietà `android:theme="@style/MyTheme"`.

Anche i temi possono ereditare con `parent` e  in essi si possono definire: colori globali, font e dimensioni, stili dei componenti, *dark mode*...

###### Riferimenti

Ci si può riferire agli attributi del tema corrente all'interno di altre definizioni di stile con `?attr/`. Perciò supponiamo di avere un tema `MyTheme`, allora si potrebbe fare;

```xml
<Button
	android:text="btn"
	android:backgroundTint="?attr/colorPrimary"
	android:textColor="?attr/colorOnPrimary" />
```

##### Drawable

Un ***drawable*** è un termine che indica una risorsa grafica che può essere disegnata a schermo (tipo immagini, risorse xml...). Esempio è `BitMap` (per le immagini) ma sempre salvate in `res/drawable`:

```xml
<ImageView 
	android:layout_width="fill_parent"
	android:layout_height="wrap_content"
	android:src="drawable/image" />
```

###### Raw

Le risorse di tipo `raw` sono in `res/raw` e sono tutte quelle per cui non viene fatta un'ottimizzazione a runtime (tipo audio/video); ed è possibile accedervi con stream di bytes (`InputStream`):

```kotlin
InputStream is = getResources().openRawResource(R.raw.videoFile)
```

###### XML

Questi sono risorse in formato XML che possono essere parsate con:

```kotlin
XMLResourceParser parser = getResources().getXML(R.xml.myfile)
```

###### Other

Altri tipi sono: `layout`, `animation` e `menu`.

##### Alternative e best-matching

...

###### Cambiamenti a runtime

Cambiando lingua o ruotando lo schermo a runtime android distrugge e ricrea l'activity; se si volesse forzare la non-ricreazione, basta inserire nel `manifest`:

```xml
<activity android:name=".MainActivity"
    android:configChanges="orientation|screenSize" />
```

Così non chiama `onDestroy()` ma bensì `onConfigurationChanged()`.

### Componenti grafici

(DA QUI VEDERE)

##### ListView e GridView

Visualizzano liste/griglie di elementi dinamici. Usano un **Adapter** x popolare le view dai dati.

- `ArrayAdapter`: accetta array/liste (es: `ArrayAdapter(this, android.R.layout.simple_list_item_1, users)`).
- `SimpleAdapter`: accetta dati statici e layout con + elementi.
- `BaseAdapter`: x adapter custom.

> [!info] View recycling
> L'***adapter*** crea solo le view necessarie a riempire lo schermo. Scorrendo, il metodo `getView()` riceve `convertView` (la view uscita dallo schermo) x riutilizzarla ed evitare troppi `inflate` (lenti).
> PERCHE ADAPTER? PERFORMANCE?

###### Custom adapter

Per *adapter custom* estende `BaseAdapter` e si fa l'override di `getView` x mappare i dati nei widget della riga:

```kotlin
class ShoppingAdapter(...) : BaseAdapter() {
    override fun getView(position: Int, convertView: View?, parent: ViewGroup?): View {
        // Riutilizza convertView se non null, altrimenti fa inflate
        val view = convertView ?: LayoutInflater.from(context).inflate(R.layout.row_item, parent, false)
        val item = getItem(position)
        view.findViewById<TextView>(R.id.textName).text = item.name
        return view
    }
}
```

##### RecyclerView

Evoluzione di ListView. Più flessibile e performante. Usa un **Adapter**, un **ViewHolder** (mantiene riferimenti in memoria) e un **LayoutManager**.

```kotlin
// setup
recycler_view.layoutManager = LinearLayoutManager(this)
recycler_view.adapter = LectureRecyclerAdapter()
```

##### Altri componenti

###### CardView

Contenitore con angoli arrotondati e ombra (elevation) x raggruppare contenuti. Va aggiunto nelle dipendenze Gradle.

###### FrameLayout

NON FATTO? COME METTE LA ROBA FRAMELAYOUT? (una sopra l'altra?)

#### Jetpack Compose

Toolkit moderno x UI in Kotlin (niente XML). La UI è una funzione dello stato: se lo stato cambia, la UI si aggiorna (_**ricomposizione**_). 

Funzioni annotate con `@Composable`. Non usano `findViewById`, ma direttive dirette.

```kotlin
@Composable
fun MyScreen() {
    Column(
        modifier = Modifier.fillMaxSize().padding(16.dp),
        verticalArrangement = Arrangement.Center,
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text(text = "Ciao")
        Button(onClick = { /* azione */ }) { Text("Clicca") }
    }
}
```

###### Stato

La keyword `remember` salva lo stato nella composizione, mentre `mutableStateOf` crea stato osservabile. 

Uso: `var text by remember { mutableStateOf("") }`.

###### LazyColumn

```kotlin
LazyColumn {
    items(lectures) { lecture ->
        Card(modifier = Modifier.fillMaxWidth().clickable { /* click */ }) {
            Text(text = lecture.title)
        }
    }
}
```

###### Async

Le operazioni lunghe (download JSON) non si fanno sul Main thread. Si usa `LaunchedEffect` con `Dispatchers.IO`:

```kotlin
LaunchedEffect(Unit) {
    val json = withContext(Dispatchers.IO) {
        URL("https://api...").readText()
    }
    photos = parseJson(json)
}
```

Per caricare immagini dal web si usa la libreria **Coil** (`AsyncImage(model = url, ...)`) che richiede nel manifest:

```xml
<uses-permission android:name="android.permission.INTERNET"/>
```

E nel Gradle:

```kotlin
implementation("io.coil-kt:coil-compose:2.6.0")
```

(ti metto altro visto in es: configuration.orientation..., padding, arrangement..., alignment..., sintassi propria compose, @composable, modifiers, column/row, match_... ed equivalenze con modifiers, gestione click (ed eventi? lambda?), colors/onsurface..., AppCompatDelegate..., setDefault...Mode..., by remember..., mutableStateOf()..., )

### Database

Per la persistenza dei dati in android si hanno: le `SharedPreferences` o `DataStore` (database locale in cui salvare dati semplici), files in memoria (per dati non strutturati) e i database per dati strutturati.

Prima si usava SQLite, un db relazionale embeddato nel dispositivo senza server e nel quale bisognava gestire manualmente i cursor e le query SQL, andando incontro a codice verboso e + errori.

#### SQLite

Database relazionale embedded senza server. Richiede gestione manuale di query SQL e Cursor (codice verboso). Si usa `SQLiteOpenHelper` x creare/aggiornare il db, `SQLiteDatabase` x le query, `ContentValues` x insert/update, e `Cursor` x scorrere i risultati.

```kotlin
// Esempio lettura
val db = readableDatabase
val cursor = db.rawQuery("SELECT * FROM $TABLE_NAME", null)
if (cursor.moveToFirst()) {
    do {
        val name = cursor.getString(cursor.getColumnIndexOrThrow(COL_NAME))
    } while (cursor.moveToNext())
}
```

SCRITTO NIENTE

#### Room

La best practice corrente è Room, una libreria Jetpack che è un'astrazione *type-safe* di SQLite che permette un accesso semplificato al database. 

![](https://i.imgur.com/X5E6sla.png)

Si basa su:

###### Entity

Elementi che rappresentano le tabelle e contrassegnati così:

```kotlin
@Entity
data class User(
	@PrimaryKey
	val id: Int,
	val name: String,
	val age: Int
)
```

###### DAO

*Data Access Objects* che permettono la definizione di query da eseguire sul database:

```kotlin
@Dao
interface UserDao {
	@Insert
	suspend fun insert(user: User)
	@Query("SELECT * FROM User")
	fun getAll(): Flow<List<User>>
}
```

Il tipo di dato `Flow` permette l'aggiornamento in real time dei dati ogni volta che cambiano nel db; mentre `suspend` indica che la funzione deve essere chiamata in una ***coroutine***.

###### Database

L'oggetto che permette la connessione al vero e proprio database Room, rappresentato così:

```kotlin
// @Database --> definisce il db ROOM
@Database(entities = [User::class], version = 1)
abstract class AppDatabase : RoomDatabase() {
	abstract fun userDao(): UserDao
}
```

##### Configurazione KSP

Per usare Room serve generare codice in automatico e ciò si fa con **KSP** (*Kotlin Symbol Processing*), uno strumento che genera codice a *compile-time* e viene usato da Room per creare DAO e codice x interagire col db.

Per questo bisogna aggiungere le seguenti dipendenze nel file `build.gradle.kts` (altrimenti il <u>progetto non compila</u>):

```kts
dependencies {
	implementation(libs.androidx.room.runtime)
	implementation(libs.androidx.room.ktx)
	ksp(libs.androidx.room.compiler)
	implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.10.0")
	implementation("androidx.lifecycle:lifecycle-runtime-compose:2.10.0")
}
```

Questo genera una dipendenza con la libreria KSP con *code generator*; poi bisogna modificare anche `libs.versions.toml` aggiungendo:

```toml
[libraries]
androidx-room-compiler= { group = "androidx.room", name = "room-compiler", version.ref= "room" }
[plugins]
ksp= { id = "com.google.devtools.ksp", version.ref= "ksp" }
```

##### MVVM

Il pattern **MVVM** (*Model-View-ViewModel*) è lo standard moderno per la costruzione di applicazioni android in quanto risolve vari problemi.

Qui i *models* sono le [[#Entity|entity]], le *views* sono le activity (coi loro xml di layout) e i *viewmodel* sono oggetti legati alle view che ne mantengono lo stato durante i cambiamenti di lifecycle.

Sono usati anche DAO x l'accesso al db e ***repository*** per configurare operazioni multiple sul db come <u>transazioni</u> in modo che siano atomiche...

###### Reattività

Per osservare (aggiornare i dati anche nel Compose con ricomposizione) si converte il `Flow` in `State`:

```kotlin
// Ricompone la UI se cambia il db
val items by viewModel.items.collectAsStateWithLifecycle(initialValue = emptyList())
```

#### Firebase

Piattaforma BaaS (Backend-as-a-Service) x dati realtime, auth, ecc.

##### Realtime Database

Database NoSQL cloud basato su JSON tree. Usa WebSockets x sync in tempo reale. Problemi: query limitate (spesso scarichi tutto e filtri lato app), poca scalabilità.

```kotlin
val database = FirebaseDatabase.getInstance()
val myRef = database.getReference("message")
myRef.setValue("Hello, World!")
```

##### Firestore

Scelta consigliata oggi. Struttura a Documenti e Collezioni. Query potenti lato server.

```kotlin
val db = FirebaseFirestore.getInstance()
db.collection("students")
  .whereEqualTo("course", "Informatica")
  .whereGreaterThan("grade", 24)
  .get()
  .addOnSuccessListener { result -> /* estrai dati */ }
```

> [!important] Best practice JSON
> Evitare nesting profondo. Se scarichi un nodo, scarichi tutti i figli.<u>Denormalizzare</u>: dividere i dati in + nodi (es. `class_enrolments` e `student_enrolments`) x gestire relazioni N-N senza scaricare dati inutili.

cos'è e cosa fa e come configurare (+ read & write / get/set? e resto dei metodi importanti principali che magari becchi dal codice)

Firebase realtime db (websockets..., communication..., problemi..., )

firestore (query, )

roba lato client vs lato server

auth

altro (json tree, nesting, N-N, antipattern, schema, denormalization...)

### Fragment

Rappresenta porzione di UI in un'Activity. Modulare, riutilizzabile, adattabile (tablet/phone).

##### Lifecycle

Lifecycle legato all'Activity ma con callback proprie (es. `onCreateView` x gonfiare il layout XML, `onViewCreated` x setup bottoni).

```kotlin
class HomeFragment : Fragment() {
    override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?): View? {
        return inflater.inflate(R.layout.fragment_home, container, false)
    }
    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        view.findViewById<Button>(R.id.buttonDetail).setOnClickListener {
            // Navigazione
        }
    }
}
```

##### Navigation

Il `Navigation component` è un modo moderno x navigare tra fragment. 

Definisce destinazioni in un file XML (`res/navigation/nav_graph.xml`). 

Si usa `FragmentContainerView` come host nell'activity. Navigazione da codice:

```kotlin
findNavController().navigate(R.id.action_homeFragment_to_detailFragment)
```

In Compose non esistono Fragment, la navigazione si fa con `NavHost` e `composable("route")`.

cosa sono, cosa fanno, perche...

metodi importanti (anche da esempi codice)

componenti utili (anche da esempi)

navigation graph eccetera

### Servizi

Componente per operazioni in background (senza UI).

1) **Background Service**: gira solo se l'app è aperta. Da Android 8+ fortemente limitato x risparmio batteria.
2) **Foreground Service**: l'utente se ne accorge, mostra una `Notification` persistente. Richiede permessi specifici (es. `FOREGROUND_SERVICE_MEDIA_PLAYBACK`).
3) **Bound Service**: client-server. L'Activity si lega con `bindService()` x chiamare metodi del service.

##### Metodi

\- `onStartCommand()`: chiamato da `startService()`. Ritorna un int (es. `START_STICKY` = il sistema lo riavvia se ucciso).

\- `onBind()`: chiamato da `bindService()`. Ritorna un `IBinder`.

```kotlin
class MusicBoundService : Service() {
    private val binder = MusicBinder()
    inner class MusicBinder : Binder() {
        fun getService(): MusicBoundService = this@MusicBoundService
    }
    override fun onBind(intent: Intent?): IBinder { return binder }
    fun play() { mediaPlayer?.start() } // Metodo richiamabile dall'activity
}
```

##### Foreground service

Si avvia con `startForegroundService(intent)` e nel service si chiama `startForeground(1, notification)`.

```kotlin
// Nel service
override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
    startForeground(1, createNotification())
    return START_STICKY
}
```

##### WorkManager

Ora invece dei _services_ Google raccomanda l'uso di _**WorkManager**_ x task differiti o periodici, che rispetta l'ottimizzazione batteria e sopravvive al riavvio dell'app.

(quanto serve e quanto c'è dentro nelle slides che non è scritto prima, valuta se integrarlo sopra o fare tutto qua, stessa cosa col fragment)

limitazioni, binder, cazzi eccetera

FINIRE DA [[#Componenti grafici]]

---

