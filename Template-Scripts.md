There are a few different types of scripts you can use across edak engine, below are empty templates of the types of scripts you can utilize:

## Character

```hx
function create() {
    // required function that lets you make your character, if there's an error, it defaults to bf
}

function update(elpased) {
    // called every frame, if used it overrides the default update functionality for the character
}

function dance() {
    // custom dance function, overrides default dance if set
}
```

## Stage

```hx
function create() {
    // required function that lets you construct your stage, if there's an error, the default stage will be loaded instead
}

function reposCharacters() {
    // allows you to reposition characters as you please
    // bf, gf and dad are available "PlayState.boyfriend", "PlayState.gf", "PlayState.dad"
}

function stepHit(step) {
    // called from the PlayState when a step is hit
    // great for dancing bg characters
}

function beatHit(beat) {
    // called from the PlayState when a beat is hit
}

function update(elapsed) {
    // blah blah blah, called every frame
}
```

## Dialogue

```hx
function create() {
    // required function that creates your dialogue box, "dia.box" must be a FlxSprite or else the dialogue will close itself
}

function createPost() {
    // called after the dialogue class is initiated
}

function update(elapsed) {
    // called every frame
}

function finish() {
    // function to close out the dialouge box, if used you must call "dia.kill()" in it!!
}
```

## Song Script (yeah it's kinda like psych engine shut up)

```hx
/* nothing in this script type is required */
function onCreate() {
    // called after all song scripts are loaded
}

function onCutscene() {
    // cutscene code goes here, if you use this, call "game.startCountdown()"!
}

function onCreatePost() {
    // called after PlayState#create is complete
}

function onCountdownTick(tick) {
   /* called for each tick on the countdown
      0 = 3
      1 = 2/Ready
      2 = 1/Set
      3 = Go!
      4 = song starting point (use onSongStart instead tbh)
   */
}

function onSongStart() {
    // called after the countdown is complete
}

function onUpdate(elapsed) {
    // i think you get it at this point, called every frame
}

function onUpdatePost() {
    // called after PlayState#update is complete
}

function onCamMove(char) {
    // called when a mustHitSection camera change is made
    // char is either "bf" or "dad"
}

function opponentNoteHit(id, direction) {
    // called when an opponent hits a note
    // id: unique number id for the note hit (kinda useless tbh)
    // direction: 0-3 (0L, 1D, 2U, 3R)
}

function goodNoteHit(id, direction) {
    // ^
}

function noteMiss(id, direction) {
    // ^
}

function onEndSong() {
    // called when the song's about to end, if you use this, call "game.endSong()"!
}

function onStepHit(step) {
    // called when a step is hit
}

function onBeatHit(beat) {
    // called when a beat is hit
}
```