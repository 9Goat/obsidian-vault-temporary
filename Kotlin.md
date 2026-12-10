# Kotlin basics

the 2 biggest advantages of using kotlin over  java are:

- fewer lines of code
- simplicity and  readability


## Variables

### How to declare variables

there are 3 ways to declare variables which are:

```kotlin
val message = "Bonjour tout le monde!" _// 1st: type inferred_

val message2: String = "Bonjour tout le monde!" _// 2nd: type written explicitly_

var message3: String = "Bonjour tout le monde!" _// 3rd: var + explicit type_
```

### Val and var

one of them is basic variable  the other is final that cannot change it values after intialization

| **Keyword**    | **Meaning**                                         | **Can be reassigned?** | **Java equivalent** |
| -------------- | --------------------------------------------------- | ---------------------- | ------------------- |
| val (value)    | A reference that **cannot change** once initialised | No                     | final               |
| var (variable) | A variable whose content **can change**             | Yes                    | a normal variable   |


```kotlin
val message = "Bonjour tout le monde!" _// type String is guessed (inferred)_

var counter = 0 _// type Int is guessed_

counter = counter + 1 _// OK, it is a var_
_// message = "Salut" // ERROR: Val cannot be reassigned_
```

### lateinit

we CANNOT declare a var variable without instantly intializating  it

```kotlin
var name: String      // ERROR: property must be initialized
```

the solution to that is to use the lateinit keyword

```kotlin
lateinit name: String      // Correct
```


###  Constant in kotlin

to turn a final variable into constant we add the keyword **`const`** before it

```kotlin
const val URL: String = "https://mon serveur.com"
```



### Datatypes

  
|**Type**|**Example**|**Used for**|
|---|---|---|
|Int|42|whole numbers|
|Long|42L|big whole numbers|
|Double|4.5|decimal numbers (prices)|
|Float|4.5f|smaller decimals|
|Boolean|true / false|yes/no|
|Char|'A'|one character|
|String|"text"|text|

To convert data types we have to use the following syntax:
`variable/value.toDatatype`, where we replace Datatype with the datatype we want to convert to

```kotlin
val age: Int = "22".toInt() _// String -> Int_

val price: Double = "4.5".toDouble() _// String -> Double_

val text: String = 22.toString() _// Int -> String_
val safe: Int? = "abc".toIntOrNull() _// returns null instead of crashing_

_// val d: Double = 5 // ERROR: write 5.0_

val d: Double = 5.0
```

### Strings manipulation

**inside or print**: to print a variable inside a string message in print we use the **`$variable`** syntax

```kotlin
val nom = "Ali"
print("Bonjour $nom")
```

and to concat 2 strings together we use the plus **`+`** operator

```kotlin
var msg = "Spécialité "
msg += "SEM"
msg += " club Android"
println(msg)     // Spécialité SEM club Android
```
## Null safety

to avoid crashing the programming we can add the null safety notation to our variable so that it accept null values

```kotlin
var a: String = "Hello"

_// a = null // ERROR: String cannot be null_

var message: String? = "Mon message peut être null !" _// String? can be null_

message = null _// OK_
```


**Note**: trying to call a method while it is declared with null safety will cause an error 

```kotlin
var message: String? = "hello"
// message.uppercase()          // ERROR: the value may be null
```

**Here is how to call a method when a variable is declared with null safety**:

```kotlin
// 1) Safe call ?.  : does nothing and returns null if message is null
message?.uppercase()
 
// 2) Classic check
// inside the if, Kotlin knows it is not null
if (message != null) message.uppercase()
 
// 3) Elvis operator ?:  : give a default value
val length = message?.length ?: 0
 
 
// 4) !! : "I promise it is not null" (crashes if wrong - avoid!)
val l = message!!.length
```

### Summary

  
|**Operator**|**Name**|**Meaning**|
|---|---|---|
|? after a type|nullable type|this variable may be null|
|?.|safe call|call only if not null, else result is null|
|?:|Elvis|use the right side if the left side is null|
|!!|not-null assertion|force it; crashes if null|

## Functions

A function starts with fun, then its name, parameters with types, and the return type after a colon.

```Kotlin
fun add(a: Int, b: Int): Int {
    return a + b
}
 
println(add(2, 3))     // 5
```

### Short function

if the function only contains a single line we can write it like this

```kotlin
fun add(a: Int, b: Int) = a + b
 
private fun minOf(a: Int, b: Int) = if (a < b) a else b
```

### Unit  datatype

unit is the equivalent of void in java, when we have a method that does NOT return a value we use it

```kotlin
fun sayHello() = println("Hello !")             // returns Unit
fun sayHello2(): Unit = println("Hello !")      // same, type written
fun sayHello3(): Unit { println("Hello !") }    // same, with braces
```

## Operations in kotlin

this section will koltin operations that we see in every programming language, like loop, if else , switch,, etc

### If else operations

```kotlin
val ch = "Bonjour"
if (ch.length == 0) {
    print("la chaine est vide!")
} else if (ch.length < 5) {
    print("La chaine est courte!")
} else {
    print("La chaine est longue!")
}
```

### Switch operation

```kotlin
val x = "Samedi"
when (x) {
    "Samedi", "Dimanche" -> println("week-end")     // several values in one branch
    else -> println("jour de travail")
}
```

### for loops

```kotlin
val list = listOf("chaine1", "chaine2", "chaine3")
for (str in list) { print(str) }                        // loop on a list
 
for (i in 0..9) { print(i) }          // 0 to 9 (9 included)

list.forEach { print(it.toString()) }     // "it" is the current element
```

### while loops

```kotlin
var n = 3
while (n > 0) {          // test first
    println(n)
    n--
}
 
do {                     // body runs at least once
    println("once")
} while (false)
```

### Continue and break

work in all loops

```kotlin
while (true) {
    if (condition1) {
        continue      // jump to the next iteration, skip the rest of the body
    }
    if (condition2) {
        break         // leave the loop completely
    }
}
```

## Class and objects

kotlin by defaults generate the constructor and getters and setters for us, for example this single like of code in kotlin

```kotlin
class User(var email: String, var password: String, var age: Int)
```

is equivalent to the following code in java

![[image-454.png]]

### Objects in kotlin

unlike java we dont use the **`new`** keyword to create objects, instead we call classes the same way we call functions

```kotlin
val user = User("hello@gmail.com", "azerty", 27)   // no "new" in Kotlin!
println(user.email)               // getter: user.email
user.email = "new_email@gmail.com"    // setter
```

### Inheritance and implementation

- with parameters: inheritance
- without: implementation

```kotlin
class MainActivity : AppCompatActivity()                    // extends a class: with ()
// + implements an interface: no ()
class MainActivity : AppCompatActivity(), OnItemClickListener
```

## Access modifiers

the same as java except that we have internal instead of package

|**Modifier**|**Visible...**|
|---|---|
|public (default)|everywhere|
|private|only inside the class (or file) where it is declared|
|protected|inside the class and its subclasses|
|internal|inside the same module|

# Jetpack Compose

in compose the ui is generated depending on the given state

![[image-455.png]]

## Components

### Creating simple components with composable

![[image-457.png]]
### Displaying components

this is the equivalence of using int main in c to execute a program

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            BonjourScreen()
        }
    }
}
```

### 1. Text Components

#### Text

Displays text on screen.

- `text` (String): The text content to display
- `fontSize` (TextUnit): Size of the text (e.g., `24.sp`)
- `fontWeight` (FontWeight): Thickness of text (e.g., `FontWeight.Bold`, `FontWeight.Normal`)
- `color` (Color): Color of the text (e.g., `Color.Blue`, `Color.White`)

```kotlin
Text(
    text = "Bonjour tout le monde!",
    fontSize = 24.sp,
    fontWeight = FontWeight.Bold,
    color = Color.Blue
)
```

---

### 2. Button Components

#### Button

A clickable button with a content slot.

- `onClick` (() -> Unit): Lambda executed when button is clicked
- `enabled` (Boolean): Whether the button is clickable (optional)
- `modifier` (Modifier): Styling, sizing, and positioning (optional)
- `content` (@Composable): Content inside the button (typically a Text)

```kotlin
Button(
    onClick = { println("Button clicked!") },
    enabled = true,
    modifier = Modifier.padding(8.dp)
) {
    Text("Click me")
}
```

---

### 3. Image Components

#### Image

Displays an image from resources.

- `painter` (Painter): The image resource (e.g., `painterResource(R.drawable.photo)`)
- `contentDescription` (String): Accessibility description of the image
- `modifier` (Modifier): Size, padding, and other styling (optional)

```kotlin
Image(
    painter = painterResource(id = R.drawable.photo),
    contentDescription = "Profile picture",
    modifier = Modifier
        .size(120.dp)
        .padding(8.dp)
)
```

---

### 4. Spacing Components

#### Spacer

Adds empty space between elements.

- `modifier` (Modifier): Must specify `height()` or `width()` to determine space size

```kotlin
Column {
    Text("First item")
    Spacer(modifier = Modifier.height(16.dp))
    Text("Second item")
}
```

---

### 5. Text Input Components

#### TextField

Standard text input field.

- `value` (String): Current text value in the field
- `onValueChange` ((String) -> Unit): Callback when text changes, receives new text
- `modifier` (Modifier): Styling and sizing (optional

```kotlin
var name by remember { mutableStateOf("") }

TextField(
    value = name,
    onValueChange = { newText -> name = newText },
    modifier = Modifier.fillMaxWidth()
)
```

#### OutlinedTextField

Text input with an outline border.

- `value` (String): Current text value in the field
- `onValueChange` ((String) -> Unit): Callback when text changes
- `label` (@Composable): Label text displayed inside the field (optional)
- `modifier` (Modifier): Styling and sizing (optional)

```kotlin
var email by remember { mutableStateOf("") }

OutlinedTextField(
    value = email,
    onValueChange = { email = it },
    label = { Text("Email") },
    modifier = Modifier.fillMaxWidth()
)
```

---

### 6. Selection Components

#### Checkbox

A checkbox that can be checked/unchecked.

- `checked` (Boolean): Current checked state
- `onCheckedChange` ((Boolean) -> Unit): Callback when state changes, receives new state

```kotlin
var isChecked by remember { mutableStateOf(false) }

Row(verticalAlignment = Alignment.CenterVertically) {
    Checkbox(
        checked = isChecked,
        onCheckedChange = { isChecked = it }
    )
    Text("Accept terms")
}
```

#### Switch

A toggle switch (on/off).

- `checked` (Boolean): Current on/off state
- `onCheckedChange` ((Boolean) -> Unit): Callback when toggled, receives new state

```kotlin
var isDarkMode by remember { mutableStateOf(false) }

Row(verticalAlignment = Alignment.CenterVertically) {
    Text("Dark Mode")
    Spacer(modifier = Modifier.width(8.dp))
    Switch(
        checked = isDarkMode,
        onCheckedChange = { isDarkMode = it }
    )
}
```

#### RadioButton

A radio button for single selection.

- `selected` (Boolean): Whether this option is currently selected
- `onClick` (() -> Unit): Callback when the radio button is clicked

```kotlin
var selectedOption by remember { mutableStateOf("Option A") }

Column {
    listOf("Option A", "Option B").forEach { option ->
        Row(verticalAlignment = Alignment.CenterVertically) {
            RadioButton(
                selected = (option == selectedOption),
                onClick = { selectedOption = option }
            )
            Text(option)
        }
    }
}
```

---

### 7. Container Components

#### Card

A material design card with elevation and rounded corners.

- `modifier` (Modifier): Padding, size, and positioning (optional)
- `elevation` (Dp): Shadow depth (e.g., `CardDefaults.cardElevation(4.dp)`)
- `content` (@Composable): Content inside the card

```kotlin
Card(
    modifier = Modifier
        .fillMaxWidth()
        .padding(16.dp),
    elevation = CardDefaults.cardElevation(defaultElevation = 4.dp)
) {
    Column(modifier = Modifier.padding(16.dp)) {
        Text("Card Title", fontWeight = FontWeight.Bold)
        Spacer(modifier = Modifier.height(4.dp))
        Text("This is the content inside the card.")
    }
}
```

---

### 8. Layout Components

#### Column

![[image-460.png]]

Arranges children vertically in a sequence.

- `modifier` (Modifier): Size, padding, background, etc.
- `verticalArrangement` (Arrangement): How children are distributed vertically (Start, Center, End, SpaceBetween, SpaceAround, SpaceEvenly)
- `horizontalAlignment` (Alignment): How children are aligned horizontally (Start, CenterHorizontally, End)

```kotlin
Column(
    modifier = Modifier
        .fillMaxSize()
        .padding(16.dp),
    verticalArrangement = Arrangement.Center,
    horizontalAlignment = Alignment.CenterHorizontally
) {
    Text("Top")
    Text("Middle")
    Text("Bottom")
}
```

#### Row

![[image-466.png]]

Arranges children horizontally in a sequence.

- `modifier` (Modifier): Size, padding, background, etc.
- `horizontalArrangement` (Arrangement): How children are distributed horizontally (Start, Center, End, SpaceBetween, SpaceAround, SpaceEvenly)
- `verticalAlignment` (Alignment): How children are aligned vertically (Top, CenterVertically, Bottom)

```kotlin
Row(
    modifier = Modifier
        .fillMaxWidth()
        .padding(16.dp),
    horizontalArrangement = Arrangement.SpaceBetween,
    verticalAlignment = Alignment.CenterVertically
) {
    Text("Left")
    Text("Center")
    Text("Right")
}
```

#### Box

![[image-467.png]]

Stacks children on top of each other (equivalent to FrameLayout).

- `modifier` (Modifier): Size of the box
- `contentAlignment` (Alignment): Default alignment for all children (TopStart, TopCenter, TopEnd, CenterStart, Center, CenterEnd, BottomStart, BottomCenter, BottomEnd)
- `content` (@Composable): Children that will be stacked

```kotlin
Box(
    modifier = Modifier
        .size(150.dp)
        .background(Color.LightGray),
    contentAlignment = Alignment.Center
) {
    Image(
        painter = painterResource(id = R.drawable.photo),
        contentDescription = "Background"
    )
    Text("Overlay", color = Color.White, fontWeight = FontWeight.Bold)
}
```

---

### 9. List Components

![[image-468.png]]

#### LazyColumn

Efficient scrolling vertical list for large datasets.

- `modifier` (Modifier): Size constraints and styling
- `content` (LazyListScope): DSL block containing `items()` calls
    - `items(list)` (List): Iterates over a list of data
    - `item` (Any): Single item in the list

```kotlin
val fruits = listOf("Apple", "Banana", "Orange", "Mango")

LazyColumn(modifier = Modifier.fillMaxSize()) {
    item {
        Text("Fruits List", fontWeight = FontWeight.Bold, modifier = Modifier.padding(8.dp))
    }
    items(fruits) { fruit ->
        Text(text = fruit, modifier = Modifier.padding(8.dp))
    }
}
```

#### LazyRow

Efficient scrolling horizontal list for large datasets.

- `modifier` (Modifier): Size constraints and styling
- `content` (LazyListScope): DSL block containing `items()` calls
    - `items(list)` (List): Iterates over a list of data
    - `item` (Any): Single item in the list

```kotlin
val tags = listOf("Kotlin", "Compose", "Android", "UI")

LazyRow(
    modifier = Modifier.fillMaxWidth(),
    horizontalArrangement = Arrangement.spacedBy(8.dp)
) {
    items(tags) { tag ->
        Card(modifier = Modifier.padding(4.dp)) {
            Text(text = tag, modifier = Modifier.padding(12.dp))
        }
    }
}
```

#### LazyVerticalGrid

Efficient scrolling grid layout.

- `columns` (GridCells): Grid configuration (Fixed(n) for fixed columns, Adaptive for auto-sizing)
- `modifier` (Modifier): Size constraints and styling
- `content` (LazyGridScope): DSL block containing `items()` calls
    - `items(list)` (List): Iterates over a list of data
    - `item` (Any): Single item in the grid

```kotlin
val numbers = (1..12).toList()

LazyVerticalGrid(
    columns = GridCells.Fixed(3),
    modifier = Modifier.fillMaxSize()
) {
    items(numbers) { number ->
        Card(modifier = Modifier.padding(4.dp)) {
            Text(
                text = "Item $number",
                modifier = Modifier.padding(16.dp)
            )
        }
    }
}
```


 
|**Old world (Views)**|**New world (Compose)**|
|---|---|
|TextView|Text()|
|Button|Button()|
|LinearLayout (vertical)|Column()|
|LinearLayout (horizontal)|Row()|
|FrameLayout|Box()|
|findViewById()|not needed|
|setText() / LiveData|state (mutableStateOf)|
|Observer|recomposition|
|RecyclerView + Adapter + ViewHolder|LazyColumn / LazyRow|
|GridView|LazyVerticalGrid|

### Modifiers

#### **Size & Dimension Modifiers**

- `Modifier.fillMaxSize()` – Fills the entire available space (both width and height)
- `Modifier.fillMaxWidth()` – Fills the entire available width
- `Modifier.fillMaxHeight()` – Fills the entire available height
- `Modifier.height(100.dp)` – Sets a specific height
- `Modifier.width(100.dp)` – Sets a specific width
- `Modifier.size(56.dp)` – Sets both width and height to the same value

#### **Spacing Modifiers**

![[image-463.png]]

- `Modifier.padding(16.dp)` – Adds space around the component (equivalent to margins)
- `Modifier.padding(8.dp)` – Can be applied to individual elements inside containers
- `Modifier.padding(start = 12.dp)` – Directional padding (start/end/top/bottom)

#### **Arrangement** (For Row/Column - controls spacing on main axis)

![[image-461.png]]

- `Arrangement.Start` – Aligns items to the start
- `Arrangement.Center` – Centers items
- `Arrangement.End` – Aligns items to the end
- `Arrangement.SpaceBetween` – Distributes space between items
- `Arrangement.SpaceAround` – Distributes space around items
- `Arrangement.SpaceEvenly` – Distributes space evenly

#### **Alignment** (For Row/Column - controls cross-axis alignment)

![[image-462.png]]

- `Alignment.CenterHorizontally` – Centers children horizontally (in Column)
- `Alignment.CenterVertically` – Centers children vertically (in Row)
- `Alignment.Top` – Aligns to top
- `Alignment.Bottom` – Aligns to bottom
- `Alignment.Center` – Centers content (in Box)
- `Alignment.TopEnd` – Positions at top-end corner (in Box)

![[image-465.png]]

#### **Weight** (Space distribution)

![[image-464.png]]

- `Modifier.weight(1f)` – Takes up proportion of available space (e.g., 1/3)
- `Modifier.weight(2f)` – Takes up double the space of weight(1f) (e.g., 2/3)

#### **Visual Styling**

- `Modifier.background(Color.Blue)` – Sets background color
- `Modifier.background(Color.Blue, CircleShape)` – Background with specific shape
- `Modifier.background(Color.LightGray)` – Light gray background

#### **Layout-Specific Parameters**

- `verticalArrangement = Arrangement.Center` – For Column (vertical spacing)
- `horizontalAlignment = Alignment.CenterHorizontally` – For Column (horizontal positioning)
- `horizontalArrangement = Arrangement.SpaceEvenly` – For Row (horizontal spacing)
- `verticalAlignment = Alignment.CenterVertically` – For Row (vertical positioning)
- `contentAlignment = Alignment.Center` – For Box (positioning of stacked children)


in kotlin, components can be used multiple times

![[image-456.png]]

## stateful components

to make a composable component stateful we use the following syntax

**`var compteur by remember { mutableStateOf(0) }`**

- **`compteur`** is the variable that will determine the state of the component
- **`by remember`** keyword used to specify a stateful variable
- **`mutableStateOf(0)`** determines the starting value of the variable, in this case 0

whenever the value of that variable changes, the composable component will automatically detect it and update the ui of the component
### Examples

![[image-458.png]]
![[image-459.png]]

#### 1. Counter with `remember` and `mutableStateOf`

```kotlin
@Composable
fun CounterScreen() {
    var compteur by remember { mutableStateOf(0) }

    Column(
        modifier = Modifier.padding(16.dp),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text(text = "Compteur : $compteur", fontSize = 24.sp)
        Spacer(modifier = Modifier.height(8.dp))
        Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
            Button(onClick = { compteur++ }) {
                Text("+1")
            }
            Button(onClick = { compteur = 0 }) {
                Text("Reset")
            }
        }
    }
}
```

#### 2. Stateful Input (`TextField` + `Switch`)

```kotlin
@Composable
fun ProfileForm() {
    var name by remember { mutableStateOf("") }
    var notificationsEnabled by remember { mutableStateOf(true) }

    Column(modifier = Modifier.padding(16.dp)) {
        OutlinedTextField(
            value = name,
            onValueChange = { name = it },
            label = { Text("Nom") },
            modifier = Modifier.fillMaxWidth()
        )
        Spacer(modifier = Modifier.height(12.dp))
        Row(verticalAlignment = Alignment.CenterVertically) {
            Text("Notifications")
            Spacer(modifier = Modifier.width(8.dp))
            Switch(
                checked = notificationsEnabled,
                onCheckedChange = { notificationsEnabled = it }
            )
        }
        Spacer(modifier = Modifier.height(8.dp))
        Text("Bonjour $name! Notifications: ${if (notificationsEnabled) "ON" else "OFF"}")
    }
}
```

#### 3. Surviving Screen Rotation with `rememberSaveable`

`remember` resets when the screen rotates (Activity is recreated). Use `rememberSaveable` to keep the state across configuration changes:

```kotlin
@Composable
fun PersistentCounter() {
    var count by rememberSaveable { mutableStateOf(0) }

    Button(onClick = { count++ }) {
        Text("Clicked $count times")
    }
}
```

### Shared states

a state can be passed  as a parameter to an another component, and when the value of the passed parameter changes it will also update that component UI

```kotlin
@Composable
fun Ecran() {
    var compteur by remember { mutableStateOf(0) }    // the parent owns the state
    Affichage(compteur)                               // value goes DOWN
    Bouton(onClick = { compteur++ })                  // event comes UP
}
 
@Composable
fun Affichage(valeur: Int) {
    Text("Valeur : $valeur")
}
 
@Composable
fun Bouton(onClick: () -> Unit) {
    Button(onClick = onClick) { Text("+1") }
}
```

### State list

sometimes a single state variable is not enough, which is why we can use a statelist to store multiple values

```kotlin
val commandes = remember { mutableStateListOf<String>() }
Button(
onClick = {
 commandes.add("Pizza ${commandes.size + 1}") 
 }) {
  Text("Ajouter") 
  }
commandes.forEach { Text(it) }
```

## Menus

In Jetpack Compose, menus are built using `DropdownMenu` and `DropdownMenuItem`, controlled by a `Boolean` state (`expanded`) that decides whether the menu is open or closed.

- `DropdownMenu`: Container for the menu items
  - `expanded` (Boolean): `true` to show the menu, `false` to hide it
  - `onDismissRequest` (() -> Unit): Called when the user taps outside the menu (usually sets `expanded = false`)
- `DropdownMenuItem`: A single clickable option inside the menu
  - `text` (@Composable): The label displayed for the option (e.g., `Text("Settings")`)
  - `onClick` (() -> Unit): Action executed when the option is clicked (don't forget to set `expanded = false`)

> **Note:** Wrap the trigger (like a `Button` or `IconButton`) and the `DropdownMenu` inside a `Box` so the menu anchors properly to the trigger.

### Simple Dropdown Menu

```kotlin
@Composable
fun SimpleMenu() {
    var expanded by remember { mutableStateOf(false) }

    Box {
        Button(onClick = { expanded = true }) {
            Text("Open Menu")
        }

        DropdownMenu(
            expanded = expanded,
            onDismissRequest = { expanded = false }
        ) {
            DropdownMenuItem(
                text = { Text("Profile") },
                onClick = {
                    expanded = false
                    // Handle Profile click
                }
            )
            DropdownMenuItem(
                text = { Text("Settings") },
                onClick = {
                    expanded = false
                    // Handle Settings click
                }
            )
            DropdownMenuItem(
                text = { Text("Logout") },
                onClick = {
                    expanded = false
                    // Handle Logout click
                }
            )
        }
    }
}
```


## Communication between activities with intent

![[image-469.png]]

Android apps are made of **Activities** (screens). An **Intent** is the message used to start another Activity, with or without data.

Activity A ── Intent (action + data URI + extras) ──► Activity B

 
|**Intent type**|**How it works**|
|---|---|
|**Explicit**|You **name the class** of the Activity to open (inside your own app).|
|**Implicit**|You **describe an action**; Android chooses the app (call, share, open a web page...).|

### Explicit intent

#### sending explicit intent without parameters/variables

```kotlin
val context = this@MainActivity
val intent = Intent(context, SecondActivity::class.java)
context.startActivity(intent)
```

**Parameters:**

- `context`: The current Activity context (`this@MainActivity`)
- `SecondActivity::class.java`: The target Activity class reference
- `startActivity(intent)`: Method to launch the Activity

#### with parameters

```kotlin
val context = this@MainActivity
val intent = Intent(context, ProfileActivity::class.java)
intent.putExtra("nom", "Rayan")
intent.putExtra("age", 22)
context.startActivity(intent)
```

**Parameters:**

`putExtra(key: String, value: Any)`: Adds data to the intent
- `key`: String identifier for the data
- `value`: The data (String, Int, Boolean, Parcelable, etc.)


#### receiving the intent

```kotlin
class ProfileActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val nom = intent.getStringExtra("nom") ?: "Inconnu"
        val age = intent.getIntExtra("age", 0)
        setContent {
            ProfileScreen(nom, age)
        }
    }
}
```

**Parameters:**

- `intent.getStringExtra(key)`: Retrieves String data (returns null if not found, use `?:` for default)
- `intent.getIntExtra(key, defaultValue)`: Retrieves Int data with default value

### implicit intent

implicit intent are defined by their actions, they dont rely on other pages to execute their actions

| Action         | Constant               | Data (URI)                 | Key Extras                                    | setType()      | Use Case               |
| -------------- | ---------------------- | -------------------------- | --------------------------------------------- | -------------- | ---------------------- |
| **View URL**   | `Intent.ACTION_VIEW`   | `Uri.parse("https://...")` | None                                          | None           | Open browser           |
| **Dial Phone** | `Intent.ACTION_DIAL`   | `Uri.parse("tel:...")`     | None                                          | None           | Open phone number dial |
| **Send Email** | `Intent.ACTION_SENDTO` | `Uri.parse("mailto:...")`  | `Intent.EXTRA_SUBJECT`<br>`Intent.EXTRA_TEXT` | None           | Send email             |
| **Share Text** | `Intent.ACTION_SEND`   | None                       | `Intent.EXTRA_TEXT`                           | `"text/plain"` | Share to any app       |
| **Open Map**   | `Intent.ACTION_VIEW`   | `Uri.parse("geo:...")`     | None                                          | None           | Show location          |

```kotlin
// View URL
Intent(Intent.ACTION_VIEW, Uri.parse("https://android.com"))

// Dial
Intent(Intent.ACTION_DIAL, Uri.parse("tel:0612345678"))

// Email
Intent(Intent.ACTION_SENDTO, Uri.parse("mailto:a@b.fr"))
    .putExtra(Intent.EXTRA_SUBJECT, "Subject")

// Share Text
Intent(Intent.ACTION_SEND)
    .putExtra(Intent.EXTRA_TEXT, "Hello")
    .setType("text/plain")

// Map Location
Intent(Intent.ACTION_VIEW, Uri.parse("geo:48.85,2.35"))
```

#### sending implicit intent

```kotlin
val context = this@MainActivity
val intent = Intent(Intent.ACTION_VIEW, Uri.parse("https://www.android.com"))
context.startActivity(intent)
```

**Parameters:**

- `Intent.ACTION_VIEW`: The action constant (view the data)
- `Uri.parse(url)`: Parses the URL string into a Uri object

private var savedValue = ""

lifecycleScope.launch {
    lire().collect { value ->
        savedValue = value
    }
}



## Coroutines

A `suspend` function cannot be called directly from regular code because it needs to run inside a **Coroutine Scope**. 

There are 3 main ways to launch and use a coroutine:

### 1. In a UI Event / Button (`rememberCoroutineScope`)
Used when you want to trigger a suspend function from a user interaction (like a button click):

```kotlin
@Composable
fun MyScreen() {
    val scope = rememberCoroutineScope()

    Button(onClick = {
        scope.launch {
            fetchData() // suspend function called safely
        }
    }) {
        Text("Load Data")
    }
}
````

### 2. On Screen Load / State Change (`LaunchedEffect`)

Used when you want to run a suspend function automatically as soon as the Composable appears, or whenever a specific key changes:

```kotlin
@Composable
fun UserScreen(userId: String) {
    var data by remember { mutableStateOf("Loading...") }

    // Runs automatically when Composable enters screen or when userId changes
    LaunchedEffect(userId) {
        data = fetchUserData(userId)
    }

    Text(data)
}
```

### 3. Inside a ViewModel (`viewModelScope`)

The recommended approach for business logic. The coroutine is automatically cancelled when the ViewModel is destroyed:

```kotlin
class MyViewModel : ViewModel() {
    var result by mutableStateOf("")
        private set

    fun loadData() {
        viewModelScope.launch {
            result = repository.fetchData()
        }
    }
}
```