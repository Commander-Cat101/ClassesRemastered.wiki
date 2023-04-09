## ClassBase Overview
ClassBase is the framework of all the classes, this has the data for all classes. At runtime all types that inherit ClassBase are put into a list of avalible classes. 

## ClassBase Properties
`virtual bool ShowInSelector { get; set; } = true`
ClassBase.ShowInSelector determines whether the class is shown in the select screen

`abstract string ClassBase.Name { get; }`
ClassBase.Name is the name used in the selection menu

`abstract string ClassBase.Description { get; }`
ClassBase.Description is the description for the given class

`abstract string ClassBase.Pros { get; }`
ClassBase.Pros are the pros stitched together with the cons too form the effects of the class

`abstract string ClassBase.Cons { get; }`
ClassBase.Pros are the cons stitched together with the pros too form the effects of the class. The pros and cons are stitched together by "- Pros \n" + ClassBase.Pros + "\n\n- Cons \n" + ClassBase.Cons

`abstract Sprite ClassBase.Icon { get; }`
ClassBase.Icon is the icon used to represent the class in the select screen, and when selected becomes the icon for the button into the select screen

`abstract void EditTower(Tower tower)`
ClassBase.EditTower is called upon placing or upgrading a tower, it can be used to easily manipulate towers

## ClassBase Example
An example of a class is the Giant

`
public class Giant : ClassBase
    {
        public override string Name => "Giant";
        public override string Description => "With Dr.Monkey's Giant Potion all monkeys can grow to the size of pat fusty";

        public override string Pros => "All Towers Become BIG \nAll Towers Get Double Damage (up to +5)\nAll Towers Get Double Pierce\nPat Fusty Gets 1.5x Attack Speed";

        public override string Cons => "All Towers Have A 1.5x Large Footprint\nAll Towers Other Than Pat Fusty Get Less Attack Speed";

        public override Sprite Icon => ModContent.GetSprite<ClassesRemasteredMain>("Giant");
        public override void EditTower(Tower tower)
        {
            var Tower = tower.rootModel.Cast<TowerModel>().Duplicate();
            Tower.displayScale = 1.3f;
            if (Tower.footprint.Is<CircleFootprintModel>())
            {
                Tower.footprint.Cast<CircleFootprintModel>().radius *= 1.5f;
            }
            if (Tower.footprint.Is<RectangleFootprintModel>())
            {
                Tower.footprint.Cast<RectangleFootprintModel>().xWidth *= 1.5f;
                Tower.footprint.Cast<RectangleFootprintModel>().yWidth *= 1.5f;
            }
            foreach (var damagemodel in Tower.GetDescendants<DamageModel>().ToArray())
            {
                if (damagemodel.damage < 6)
                {
                    damagemodel.damage *= 2;
                }
                else
                {
                    damagemodel.damage += 5;
                }
            }
            foreach (var projmodel in Tower.GetDescendants<ProjectileModel>().ToArray())
            {
                projmodel.pierce *= 2f;
            }
            if (Tower.baseId == "PatFusty")
            {
                foreach (var weapon in Tower.GetDescendants<WeaponModel>().ToArray())
                {
                    weapon.rate *= 0.66f;
                }
            }
            else
            {
                foreach (var weapon in Tower.GetDescendants<WeaponModel>().ToArray())
                {
                    weapon.rate *= 2f;
                }
            }
            tower.UpdateRootModel(Tower);
        }
    }
`