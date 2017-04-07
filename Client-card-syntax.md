* Battlecry
  * Need to exclude the playing card itself. The playing card is considered in play when called battlecry.
````````
static auto GetSpecifiedTargets(Contexts::SpecifiedTargetGetter context) {
	context.allow_no_target = false; // TODO: make sure is this necessary
	return TargetsGenerator(context.player_).Targetable();
}
static void Battlecry(Contexts::OnPlay context) {
	state::CardRef target = context.GetTarget();
	if (!target.IsValid()) return;
	context.manipulate_.Character(context.GetTarget())
		.Damage(context.card_ref_, 1);
}
````````
````
static auto GetSpecifiedTargets(Contexts::SpecifiedTargetGetter context) {
	return TargetsGenerator(context.player_).Targetable();
}
static void Battlecry(Contexts::OnPlay context) {
	context.manipulate_.Character(context.GetTarget()).Heal(
		context.card_ref_, 2);
}
````
* Register event
````
static bool HandleEvent(state::CardRef self, state::Events::EventTypes::OnTurnStart::Context context) {
	state::PlayerIdentifier owner = context.manipulate_.GetCard(self).GetPlayerIdentifier();
	if (owner != context.manipulate_.Board().GetCurrentPlayerId()) return true;

	if (context.manipulate_.GetRandom().Get(2) == 0) return true;
	context.manipulate_.Hero(owner).DrawCard();
	return true;
}
Card_EX1_557() {
	RegisterEvent<MinionInPlayZone, NonCategorized_SelfInLambdaCapture,
		state::Events::EventTypes::OnTurnStart>();
}
````
* Deathrattle
````
Card_EX1_029() {
	this->deathrattle_handler.Add([](FlowControl::deathrattle::context::Deathrattle context) {
		context.manipulate_.Hero(context.player_.Opposite())
			.Damage(context.card_ref_, 2);
	});
}
````
````
this->deathrattle_handler.Add([](FlowControl::deathrattle::context::Deathrattle context) {
	SummonAt(context, context.player_, context.zone_pos_, Cards::ID_EX1_531);
	SummonAt(context, context.player_, context.zone_pos_, Cards::ID_EX1_531);
});
````
* Spell
````
Card_EX1_277() {
			onplay_handler.SetOnPlayCallback([](FlowControl::onplay::context::OnPlay const& context) {
				int damage = 0;
				context.manipulate_
					.Board()
					.CalculateFinalDamageAmount(context.card_ref_, 3, &damage);

				Targets targets = TargetsGenerator(context.player_).Enemy(context).Alive().GetInfo();
				for (int i = 0; i < damage; ++i) {
					state::CardRef target = context.manipulate_.GetRandomTarget(targets);
					assert(target.IsValid());
					context.manipulate_
						.Character(target)
						.ConductFinalDamage(context.card_ref_, 1);
				}
			});
		}
```