## Update Loop
Testing the system update loop of your game is simple. An `Updater` instance is responsible for providing the `IEngine` with accurate elapsed time. The `IEngine` then handles fixed-time and variable-time update loops and iterates over systems accordingly.
```
var root = new AtlasEntity(true);
var engine = root.AddComponent<IEngine, AtlasEngine>(new AtlasEngine());
Updater updater = new Updater(engine.Update);
updater.IsRunning = true;
```
Once you start working with a framework that provides an update loop for you (i.e. MonoGame), simply add the update call to whatever update method your framework provides. 
```
protected override void Update(GameTime gameTime)
{
    engine.Update(gameTime.ElapsedGameTime.TotalSeconds);
    base.Update(gameTime);
}
```