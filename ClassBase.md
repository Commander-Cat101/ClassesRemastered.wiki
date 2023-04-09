## ClassBase Overview
ClassBase is the framework of all the classes, this has the data for all classes. At runtime all types that inherit ClassBase are put into a list of available classes. 

## ClassBase Properties

`abstract string ClassBase.Name { get; }`
ClassBase.Name is the name used in the selection menu

`abstract string ClassBase.Description { get; }`
ClassBase.Description is the description for the given class

`abstract string ClassBase.Pros { get; }`
ClassBase.Pros are the pros stitched together with the cons to form the effects of the class

`abstract string ClassBase.Cons { get; }`
ClassBase.Pros are the cons stitched together with the pros to form the effects of the class. The pros and cons are stitched together by "- Pros \n" + ClassBase.Pros + "\n\n- Cons \n" + ClassBase.Cons

`abstract Sprite ClassBase.Icon { get; }`
ClassBase.Icon is the icon used to represent the class in the select screen, and when selected becomes the icon for the button into the select screen

`abstract void EditTower(Tower tower)`
ClassBase.EditTower is called upon placing or upgrading a tower, it can be used to easily manipulate towers

`virtual bool ShowInSelector { get; set; } = true`
ClassBase.ShowInSelector determines whether the class is shown in the select screen

`virtual float CashMultiplier { get; } = 1f`
ClassBase.CashMultiplier makes it easy to change the amount of cash you get from all sources

`virtual int EffectsHeight { get; } = 800`
ClassBase.EffectsHeight sets the height of the text in the effects panel

## ClassBase Example
An example of a class is the early version of the Giant. This class makes all towers visuals bigger

```
public class Giant : ClassBase
    {
        public override string Name => "Giant";
        public override string Description => "With Dr.Monkeys Giant Potion all monkeys can grow to the size of pat fusty";

        public override string Pros => "All Towers Become BIG";

        public override string Cons => "FirstLineOfCons\nSecondLineOfCons";

        public override Sprite Icon => ModContent.GetSprite<ClassesRemasteredMain>("Giant");
        public override void EditTower(Tower tower)
        {
            var Tower = tower.rootModel.Cast<TowerModel>().Duplicate();
            Tower.displayScale = 1.3f;
            tower.UpdateRootModel(Tower);
        }
    }
```