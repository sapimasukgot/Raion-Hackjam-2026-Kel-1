# Rukun Tetangga

Survive 7 days under siege from full-moon cultist villagers. *Rukun Tetangga* is a point-and-click folk-horror survival game where every favor is paid in blood.

Built in 1 week for **Raion Hackjam 2026** (Theme: *"A Sacrifice Must Be Made"*), winner of **Best Game Design**.  
No generative AI was used in making this game.

**Play on itch.io:** https://udangbakarmcd.itch.io/rukun-tetangga *(Windows)*

## Synopsis

After refusing to join the village cult, the Setiawan family (Adrian, Amy, Boris, and Clarissa) is trapped inside their new home. Locked in the living room with dwindling supplies, they track every day through a worn diary. The neighbors keep knocking with offers of food and supplies, but the price is always a piece of your family.

## Features

- **Resource management:** Ration food, medicine, tools, and knives to keep the family alive through hunger, illness, and attacks from outside.
- **Blood barter:** Trade body parts for supplies when there is no other way to last another day.
- **Night expeditions:** Sneak out into the fog to scavenge, risking injury, disappearance, or death.
- **Day 7 dilemma:** Hand over one family member as a sacrifice, or refuse and starve together inside the house.
- **Diary UI storytelling:** Every event, injury, and shift in the house unfolds through handwritten entries in a weathered notebook.

## Controls

- **Mouse (Point-and-Click):** Read the diary, manage rations and items, and choose how to respond to events.

## Running Locally

### Requirements

- Unity `6000.5.9f1` (Unity 6)

### Setup

```bash
git clone https://github.com/sapimasukgot/Raion-Hackjam-2026-Kel-1.git
```

1. Open Unity Hub and select **Add > Add project from disk**, then pick the cloned folder.
2. Open the project using Unity `6000.5.9f1`.
3. Load `Assets/Scenes/MainMenu.unity` and press **Play**.

## Project Structure

```text
Raion-Hackjam-2026-Kel-1/
├── Assets/
│   ├── Scenes/           # MainMenu.unity, Daily paper.unity
│   ├── Scripts/          # Core C# gameplay logic
│   ├── ScriptUI/         # Diary and UI controllers
│   ├── DiaryEventsData/  # Daily event data assets
│   ├── Audio/            # Gamelan recordings and sound effects
│   ├── Prefabs/          # Reusable game objects
│   └── UI Toolkit/       # UI layout assets
├── Packages/             # Unity package dependencies
└── ProjectSettings/      # Unity 6000.5.9f1 configuration
```

## Credits

### Development Team (Team 1, Raion Hackjam 2026)

- **Dave Carnegie Ongsah** - Game Designer
- **Adrin Semeion Immanuel** - Game Designer
- **Johannes Sebastian Tampubolon** - Game Engineer
- **Daud Fathin Averroes** - Game Engineer
- **Mohammad Eka Faturrachman** - Game Artist

### Audio Credits

Audio combines eerie gamelan recordings with sound effects from Pixabay:

- Door creaking: https://pixabay.com/sound-effects/search/door%20sound/
- Click sound: https://pixabay.com/sound-effects/technology-sound-of-mouse-click-4-478760/
- Flipping book: https://pixabay.com/sound-effects/search/paper%20flipping/
- Creepy atmosphere: https://pixabay.com/sound-effects/horror-005479-tense-creepy-atmosphere-51160/
- Eating: https://pixabay.com/sound-effects/people-sound-eating-free-to-use-429258/
- Stab: https://pixabay.com/sound-effects/search/stabbing%20knife%20sound/
