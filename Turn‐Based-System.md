
---

# **Turn-Based System**

The **Turn-Based System** in the PICO-8 card game prototype ensures that gameplay is structured and organized, alternating turns between the player and the AI opponent. This system is crucial for creating a strategic and fair experience, allowing both the player and the opponent to place cards on the game grid.

### **Overview**

The **Turn-Based System** is designed to:
- Alternate turns between the player and the AI.
- Allow each player to make strategic decisions, one turn at a time.
- Incorporate a delay for the AI’s move, simulating a decision-making process.

This system creates a balanced environment where both players have equal opportunities to place cards and influence the outcome of the game.

### **How It Works**

1. **Player’s Turn**: 
    - The player browses their hand, selects a card, and places it on the grid.
    - Once the card is placed, control shifts to the AI.
2. **AI’s Turn**: 
    - The AI waits for a brief delay to simulate thinking, then selects a card and places it on the grid.
    - Control shifts back to the player for the next move.

### **Key Features**

- **Turn Alternation**: The game automatically switches turns between the player and the AI after a card is placed.
- **AI Decision Delay**: The AI’s move is delayed by a few frames to mimic decision-making and provide smoother pacing.
- **Turn Indicator**: The player can see whose turn it is via a visual indicator at the bottom of the screen.

### **Code Implementation**

#### **1. Switch Turns Between Players**

The game tracks whose turn it is using a `current_player` variable. When the player places a card, the turn switches to the AI, and vice versa.

```lua
current_player = 0  -- 0 for player, 1 for AI opponent
```

The function `switch_turn()` handles the transition:

```lua
function switch_turn()
    current_player = 1 - current_player  -- Switch between 0 (player) and 1 (AI)

    -- If it's the AI's turn, set a delay before the AI moves
    if current_player == 1 then
        ai_delay = 30  -- AI waits for 30 frames (~0.5 seconds in PICO-8)
    end
end
```

In this system:
- The **current_player** alternates between 0 (player) and 1 (AI).
- The AI’s turn includes a delay to give the player time to see the results of their move.

#### **2. Handle Player Input During Their Turn**

The game only accepts input from the player when it's their turn. The player selects a card, moves the cursor, and places the card on the grid.

```lua
function handle_input()
    if current_player == 0 then  -- Only handle input during the player's turn
        -- Handle card selection and placement
        if not card_selected then
            -- Select the card using up and down buttons
            if btnp(2) then hand_cursor = max(1, hand_cursor - 1) end
            if btnp(3) then hand_cursor = min(5, hand_cursor + 1) end
            if btnp(4) then  -- Confirm card selection
                selected_card = player_cards[hand_cursor]
                card_selected = true
            end
        else
            -- Once a card is selected, place it on the grid
            if btnp(0) then cursor_x = max(1, cursor_x - 1) end
            if btnp(1) then cursor_x = min(grid_size, cursor_x + 1) end
            if btnp(2) then cursor_y = max(1, cursor_y - 1) end
            if btnp(3) then cursor_y = min(grid_size, cursor_y + 1) end
            if btnp(5) then  -- Place the card on the grid
                place_card(selected_card, cursor_x, cursor_y)
                player_cards[hand_cursor] = nil  -- Remove the card from the hand
                card_selected = false  -- Reset card selection
                switch_turn()  -- End the player's turn
            end
        end
    end
end
```

In this code:
- The player selects and places a card only during their turn (when `current_player == 0`).
- Once the card is placed, **`switch_turn()`** is called to pass control to the AI.

#### **3. AI Turn with Delay**

During the AI’s turn, the game waits for a brief delay (using `ai_delay`) before allowing the AI to make a move. This gives the game a smoother flow and prevents the AI from making instantaneous moves.

```lua
ai_delay = 0  -- AI's move delay counter

function ai_turn()
    if ai_delay > 0 then
        ai_delay = ai_delay - 1  -- Wait for the delay to finish
        return
    end

    -- AI selects the first available card and places it on the grid
    for i, card in pairs(opponent_cards) do
        if card ~= nil then
            for x = 1, grid_size do
                for y = 1, grid_size do
                    if grid[x][y] == nil then
                        place_card(card, x, y)
                        opponent_cards[i] = nil  -- Remove card from AI hand
                        switch_turn()  -- End AI's turn
                        return
                    end
                end
            end
        end
    end
end
```

In this code:
- The **AI’s turn** is delayed for 30 frames to simulate thought processing.
- The AI selects a card and places it in the first available empty spot on the grid.

#### **4. Visual Turn Indicator**

To keep the player informed about whose turn it is, a simple turn indicator is drawn at the bottom of the screen.

```lua
function draw_turn_indicator(y_offset)
    if current_player == 0 then
        print("Player's Turn", 40, y_offset, 7)
    else
        print("AI's Turn", 40, y_offset, 7)
    end
end
```

The turn indicator changes based on the value of **`current_player`**, displaying whether it's the player’s or the AI’s turn.

### **Next Steps for Enhancement**

To further improve the **Turn-Based System**, the following enhancements are planned:

#### **Next Steps**:
- [ ] **Smooth Turn Transitions**: Add animations or effects to make the transition between player and AI turns more visually appealing.
- [ ] **Advanced AI Logic**: Improve the AI’s decision-making process to make it more challenging for the player.
- [ ] **Turn Timer**: Implement a turn timer that pressures the player to make quicker decisions, adding a layer of tension to the game.

---

### **Conclusion**

The **Turn-Based System** is a fundamental component of the game, allowing for a structured and fair flow between the player and the AI. With alternating turns and a delay for the AI’s moves, the system creates a strategic and engaging gameplay experience. As development continues, additional features such as animations and improved AI logic will be added to enhance the overall flow and challenge of the game.

---
