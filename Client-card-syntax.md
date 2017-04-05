* Battlecry
````````
		static auto GetSpecifiedTargets(Contexts::SpecifiedTargetGetter context) {
			return TargetsGenerator(context.player_).Targetable();
		}
		static void Battlecry(Contexts::OnPlay context) {
			context.manipulate_.Character(context.GetTarget())
				.Damage(context.card_ref_, 1);
		}
````````