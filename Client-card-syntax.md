* Battlecry
  * Need to exclude the playing card itself. The playing card is considered in play when called battlecry.
````````
static bool GetSpecifiedTargets(Contexts::SpecifiedTargetGetter & context) {
	context.SetOptionalTargets(context.player_).Ally().Minion();
	return true;
}
static void Battlecry(Contexts::OnPlay const& context) {
	state::CardRef target = context.GetTarget();
	if (!target.IsValid()) return;
	context.manipulate_.OnBoardMinion(target).Stealth(true);

	state::CardRef card_ref = context.card_ref_;
	context.manipulate_.AddEvent<state::Events::EventTypes::OnTurnStart>(
		[card_ref](state::Events::EventTypes::OnTurnStart::Context context) {
		state::PlayerIdentifier player = context.manipulate_.GetCard(card_ref).GetPlayerIdentifier();
		if (context.manipulate_.Board().GetCurrentPlayerId() != player) return true;
		if (context.manipulate_.GetCard(card_ref).GetZone() != state::kCardZonePlay) return false;
		context.manipulate_.OnBoardMinion(card_ref).Stealth(false);
		return false;
	});
}
````````
````
static auto GetSpecifiedTargets(Contexts::SpecifiedTargetGetter context) {
	return TargetsGenerator(context.player_).Targetable();
}
static void Battlecry(Contexts::OnPlay const& context) {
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
onplay_handler.SetSpecifyTargetCallback([](Contexts::SpecifiedTargetGetter const& context) {
	*context.allow_no_target_ = false;
	*context.targets_ = TargetsGenerator(context.player_).SpellTargetable().GetInfo();
	return true; // return false if card cannot be played
});
onplay_handler.SetOnPlayCallback([](FlowControl::onplay::context::OnPlay const& context) {
	state::CardRef target = context.GetTarget();
	if (!target.IsValid()) return;
	context.manipulate_.OnBoardCharacter(target).Damage(context.card_ref_, 6);
});
````
* Enrage
````
static auto GetEnrageTarget(FlowControl::aura::contexts::AuraGetTarget context) {
	context.new_target = context.card_ref_;
}
Card_EX1_009() {
	Enrage<Card_EX1_009_Enchant>();
}
````
* Aura
````
static void AuraApplyOn(FlowControl::aura::contexts::AuraAApplyFlagOnBoard context) {
	context.manipulate_.Board().IncreaseMinionCostExtra(1);
}
static void AuraRemoveFrom(FlowControl::aura::contexts::AuraRemoveFlagFromBoard context) {
	context.manipulate_.Board().DecreaseMinionCostExtra(1);
}
Card_EX1_616() {
	BoardFlagAura<EmitWhenAlive>();
}
````
````
struct Card_CS2_222o : public Enchantment<Card_CS2_222o, Attack<1>, MaxHP<1>> {};
struct Card_CS2_222 : public MinionCardBase<Card_CS2_222> {
	static auto GetAuraTargets(FlowControl::aura::contexts::AuraGetTargets context) {
		state::PlayerIdentifier player = context.manipulate_.GetCard(context.card_ref_).GetPlayerIdentifier();
		TargetsGenerator(player)
			.Ally(context).Minion() // friendly minions
			.Exclude(context.card_ref_) // only apply on other
			.GetInfo().Fill(context.manipulate_, context.new_targets);
	}
	Card_CS2_222() {
		Aura<Card_CS2_222o, EmitWhenAlive, FlowControl::aura::kUpdateWhenMinionChanges>();
	}
};
````
* Event-hooked enchantments
````
struct Card_DREAM_05e : public EventHookedEnchantment<Card_DREAM_05e, Attack<5>, MaxHP<5>> {
	using EventType = state::Events::EventTypes::OnTurnStart;
	static void HandleEvent(EventHookedEnchantmentHandler<Card_DREAM_05e> & handler) {
		if (handler.context.manipulate_.Board().GetCurrentPlayerId() != handler.aux_data.player) return;
		handler.context.manipulate_.OnBoardMinion(handler.card_ref).Destroy();
	}
};
struct Card_DREAM_05 : public SpellCardBase<Card_DREAM_05> {
	Card_DREAM_05() {
		onplay_handler.SetSpecifyTargetCallback([](Contexts::SpecifiedTargetGetter const& context) {
			*context.allow_no_target_ = false;
			*context.targets_ = TargetsGenerator(context.player_).Minion().SpellTargetable().GetInfo();
			return true;
		});
		onplay_handler.SetOnPlayCallback([](FlowControl::onplay::context::OnPlay const& context) {
			FlowControl::enchantment::Enchantments::EventHookedEnchantment::AuxData aux_data;
			aux_data.player = context.player_;
			context.manipulate_.OnBoardMinion(context.GetTarget()).Enchant().AddEventHooked(
				Card_DREAM_05e(), aux_data);
		});
	}
};
````
* Secret
````
struct Card_EX1_294 : public SecretCardBase<Card_EX1_294> {
	static bool HandleEvent(state::CardRef self, state::Events::EventTypes::AfterMinionPlayed::Context context) {
		if (context.manipulate_.Board().GetCard(self).GetZone() != state::kCardZonePlay) return false;
		state::Cards::Card const& self_card = context.manipulate_.Board().GetCard(self);
		if (context.manipulate_.Board().GetCurrentPlayerId() == self_card.GetPlayerIdentifier()) return true;
		context.manipulate_.Secret(self).Remove();
		SummonToPlayerByCopy(context, self_card.GetPlayerIdentifier(),
			context.manipulate_.Board().GetCard(context.card_ref_));
		return false;
	};

	Card_EX1_294() {
		RegisterEvent<SecretInPlayZone, NonCategorized_SelfInLambdaCapture, state::Events::EventTypes::AfterMinionPlayed>();
	}
};
````
* Notes
````
RegisterEvents<
RegisteredEventType<InPlayZone, NonCategorized_SelfInLambdaCapture, state::Events::EventTypes::PrepareDamage>,
RegisteredEventType<InPlayZone, NonCategorized_SelfInLambdaCapture, state::Events::EventTypes::PrepareDamage>
>();
````