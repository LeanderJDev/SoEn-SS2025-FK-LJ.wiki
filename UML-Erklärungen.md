### interface IItem
Interface für für alles, was in einem View repräsentiert werden kann.

### interface ISong : IItem
Interface für ein Objekt, was die Daten über einen Song enthält.

### interface IItemList<T>
Interface für jedes Listen-Objekt, was von einem View angezeigt werden kann, z.B. eine Playlist. Generisch, um den Typ an Item zu beschreiben.

### interface IPlaylist : IItemList<ISong>
Eine Interface, was beschreibt, welche Eigenschaften eine Playlist haben muss. Erbt IItemList<ISong>, damit es von einem View angezeigt werden kann.

### interface  IPlaylistDirectory, IItemList<IPlaylist>
Ein Interface, dass eine Liste an IPlaylists darstellt, erbt IItemList<IPlaylist>, damit Playlists z.B. in dem DrawerView angezeigt werden können.

### interface  IItemAndView
Ein Interface, damit eine Klasse getestet werden kann, ob sie ein Item und gleichzeitig ein View ist, damit Views richtig genestet werden können. Wird z.B. von Drawer implementiert, da es ja eine Playlist ja eine Item ist und gleichzeitig eine Liste

### class SmoothDamp
Eine Klasse, es ermöglicht, Bewegungen weich umzusetzen. Es wird nicht mehr die Position direkt gesetzt, sondern nur eine Target-Position, und diese wird dann von Step zu Step verucht, zu erreichen. Dafür wird ein physikalisches Spring-Damp-Model verwendet. Das gleiche gilt auch für Rotation und Skalierung.

### class SmoothMovementParameters
Eine Klasse an Parametern für das SnoothDamping.

### class SmoothMovementState
Speichert den aktuellen Status eines SmoothDampings, z.B. die aktuelle Geschwindigkeit.

### class SmoothMovingObject
Ein Godot-Node-Objekt, was ein SmoothDamp hält, und es auf den eigenen Transform anwendet.

### class View
Die Basisklasse für alle Views. Ein View ist ein Godot-Objekt, wo Items angezeigt werden, und zwischen den Views bewegt werden können.

### class ViewItem
Ein ViewItem ist ein Godot-Objekt, das in einem View angezeigt wird. Es repräsentiert ein IItem-Objekt.

### class ViewItemGeneric<T> : ViewItem where T : IItem
Das gleiche wie ViewItem, aber generisch. Das heißt, das repräsentierte Item hat jetzt den Typ T, wobei T immer ein IItem ist.

### class ScrollViewContentContainer : SmoothMovingObject
Das Objekt, was als Container eines Views dient. Es ist das Objekt, was während des Scrollens tatsächlich bewegt wird. Alle ViewItems sind im Transform Children von diesem Objekt.

### class ScrollView<T> : View where T : IItem
Ein große Klasse, die eine Liste von IItem repräsentiert. Der RecordView ist z.B. ein ScrollView vom Typ ISong.
Sie enhält zwei Scrollmodi, mit Maus und mit dem Scrollrad. Es werden Animationen genutzt, um z.B. das Blättern umzusetzen.
Die Objekte können auch umsortiert werden.

### struct Animations
Eine Struktur, mit der man Animationen addieren kann. Wird vom ScrollView verwendet.

### class Playlist : IPlaylist
Eine Beispielimplementierung des IPlaylist-Interfaces.

### class MusicCollection
Diese Klasse sammelt alle Playlists, und ist für das Laden verantwortlich.

### class Drawer : ViewItemGeneric<IPlaylist>, IItemAndView
Eine Schublade. Enthält ein IPlaylist-Objekt, und da in der Schublade eine View ist, implementiert es IItemAndView als Marker.

### class RecordPackage : ViewItemGeneric<ISong>
Eine Schallplatte (In der Verpackung). Trägt ein ISong-Objekt.

### class DrawerView : ScrollView<IPlalist>
Ein View, der eine Liste an IPlaylists anzeigt.

### class RecordView
Ein View, der eine Liste ans ISongs anzeigt.

### class GarbageBin
Eine View, der alles löscht, was er bekommt. (Nicht fertig)

### class RecordGrabHandler
Eine Art Singelton (da es nur eine Instanz in der Godot main scene geben sollte), der verantworlich ist, auf Kommando der Maus, Item von View zu View zu tragen.

### class TurntableView
Ein View, der RecordPackages annimmt und abspielt. Aus zeitgründen sieht hier die tatsächliche Implementierung wesentlich anders aus.