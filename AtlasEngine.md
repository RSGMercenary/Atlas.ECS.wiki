## Update Loop
Running Atlas' system update loop is simple. An `Updater` instance can provide the `IEngine` with accurate elapsed time. The `IEngine` then handles fixed-time and variable-time update loops and iterates over systems accordingly. Once you start working with a framework that provides an update loop for you, simply add the update call to whatever update method that framework provides.

#### Updater
Calling `AtlasEngine.Update()` with `Updater`.
```
var root = new AtlasEntity(true);
var engine = root.AddComponent<IEngine, AtlasEngine>(new AtlasEngine());
var updater = new Updater(engine.Update);
updater.IsRunning = true;
```
#### Mono Game
Calling `AtlasEngine.Update()` with Mono Game's `Update()` method.
```
protected override void Update(GameTime gameTime)
{
    engine.Update(gameTime.ElapsedGameTime.TotalSeconds);
    base.Update(gameTime);
}
```