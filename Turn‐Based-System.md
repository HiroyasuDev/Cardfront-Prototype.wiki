Here’s a markdown entry for your GitHub Wiki roadmap regarding the **Turn-Based System** for your PICO-8 card game inspired by **Triple Triad**.

---

### Roadmap: Card Game Development in PICO-8

---

#### **Feature 2: Turn-Based System (Alternate Turns)**

One of the core features of our game is the turn-based system that mimics the flow of **Triple Triad**. Players and the AI take alternate turns, placing cards on the grid and flipping opponent cards based on specific conditions.

#### **Current State:**

- The player and AI take turns sequentially.
- When it's the player’s turn, they can choose a card from their hand and place it on the grid.
- The AI selects a card from its hand and places it on the grid after a short delay (30 frames).
- Cards placed on the grid have numeric values on their edges, and adjacent opponent cards can be flipped based on comparisons of the touching sides.

#### **Planned Enhancements:**

1. **Enhanced Turn Flow:**
   - Refine the system to make turns smoother, ensuring that players are clearly notified when the turn switches, both visually and through sound effects.

2. **Player Turn Flow:**
   - Ensure there is no delay between the player’s turn and their ability to place a card.
   - Improve the user experience when selecting and confirming card placement.

3. **AI Turn Logic:**
   - Implement a smarter AI that can evaluate optimal card placement based on the player's actions.
   - Keep a short delay (currently 30 frames) for the AI's card placement to allow for smoother transitions and more strategy.

4. **Turn Indicators:**
   - Add a clearer "Turn Indicator" on-screen, showing whether it is the player's turn or the AI's turn.
   - Visual highlights for the current player should be more pronounced, ensuring there’s no confusion as to whose turn it is.

5. **Flipping Cards:**
   - Expand the flipping logic to more accurately reflect **Triple Triad** rules, where adjacent cards are flipped based on card values.
   - Add animations or effects to visually emphasize when a card is flipped.

6. **Further Balancing:**
   - Balance the difficulty between the player and the AI.
   - Refine how AI selects its cards and the strategy it uses for flipping player cards.

---

#### **Code Example: Switching Turns**

Here is how the turn-based system is currently handled:

```lua
-- function to switch between the player and AI
function switch_turn()
    current_player = 1 - current_player  -- Alternate between player (0) and AI (1)

    if current_player == 1 then
        ai_delay = 30  -- Delay for AI's turn (~0.5 seconds)
    else
        ai_delay = 0  -- No delay for player's turn
    end
end
```

---

#### **Next Steps:**

- [ ] Add turn-based animations for smoother transitions.
- [ ] Refine the AI's logic for more challenging gameplay.
- [ ] Balance the card values to ensure fair flips between the player and AI.

---

This roadmap will guide our development as we continue to refine the turn-based system to create a strategic and immersive experience for players.

