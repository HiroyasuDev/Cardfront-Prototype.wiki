
---

# **Card Selection System**

The **Card Selection System** in the PICO-8 card game prototype allows players to browse through their hand of cards, choose one, and strategically place it on the game grid. This system is essential to creating a more interactive and strategic gameplay experience, giving the player control over their choices.

### **Overview**

The **Card Selection System** allows the player to:
- Browse their hand of cards using directional buttons.
- Visually see which card is currently selected.
- Place a selected card on the 3x3 grid to compete against the opponent.
- Strategize which card to place based on its values and the opponent’s cards.

This system enhances the tactical depth of the game, encouraging players to think about each card’s strengths and weaknesses before making a move.

### **How It Works**

1. **Card Browsing**: The player can scroll through their available cards using the up and down buttons, moving a cursor to indicate which card is selected.
2. **Visual Feedback**: A highlighted border indicates the selected card, and the card’s details are shown to help the player make an informed decision.
3. **Card Placement**: Once the player selects a card, they move the cursor over the grid to pick an empty spot and place the card.
4. **Card Removal**: After placing a card, it is removed from the player’s hand, ensuring that it can’t be reused in that round.

### **Key Features**

- **Smooth Navigation**: Easily browse through the cards in hand using directional input.
- **Visual Cues**: The selected card is highlighted with a border for clarity.
- **Card Placement Logic**: Players can place cards on any available spot on the grid.
- **Turn-Based Interaction**: The system works seamlessly with the game's turn-based mechanic, allowing players to select a card on their turn and place it on the grid.

### **Code Implementation**

#### **1. Selection Mechanism**

We use a `hand_cursor` variable to track the currently selected card in the player's hand. The player uses the up and down buttons to move through the cards.

```lua
hand_cursor = 1  -- To track the currently selected card in the player's hand
card_selected = false  -- To track if a card has been selected for placement
```

#### **2. Visual Feedback for Card Selection**

The selected card is visually highlighted using a border. This is handled in the `draw_hands()` function to ensure the player can always see which card is currently selected.

```lua
function draw_hands()
    for i = 1, #player_cards do
        local card = player_cards[i]
        if card ~= nil then
            local x_pos = 10
            local y_pos = 20 + (i - 1) * (hand_card_size + 5)

            -- Highlight the selected card with a border
            if i == hand_cursor and not card_selected then
                rect(x_pos - 2, y_pos - 2, x_pos + hand_card_size + 1, y_pos + hand_card_size + 1, 12)  -- Highlight border
            end

            draw_card(card, x_pos, y_pos, hand_card_size)
        end
    end
end
```

#### **3. Card Placement Logic**

Once a card is selected, the player can choose where to place it on the grid. The card is then removed from the player’s hand.

```lua
function handle_input()
    -- Handle card selection
    if not card_selected then
        if btnp(2) then  -- Move up
            hand_cursor = max(1, hand_cursor - 1)
        elseif btnp(3) then  -- Move down
            hand_cursor = min(#player_cards, hand_cursor + 1)
        end

        -- Select the card
        if btnp(4) then
            selected_card = player_cards[hand_cursor]
            card_selected = true
        end
    else
        -- Handle placing the selected card on the grid
        if btnp(5) then  -- Place the card
            place_card(selected_card, cursor_x, cursor_y)
            player_cards[hand_cursor] = nil  -- Remove the card from the hand after placing
            selected_card = nil
            card_selected = false  -- Reset the selection process
        end
    end
end
```

In this system:
- **`hand_cursor`** is used to navigate through the player's hand.
- The **visual highlight** provides clear feedback on the selected card.
- Once placed, the card is removed from the player’s hand, and the player's turn ends.

#### **4. Card Removal After Placement**

After a card is placed on the grid, it is deleted from the player's hand to avoid reusing the same card during the game.

```lua
function place_card(card, x, y)
    if x >= 1 and x <= grid_size and y >= 1 and y <= grid_size then
        if grid[x][y] == nil then
            grid[x][y] = card
            del(player_cards, card)  -- Remove card from the player's hand
        end
    end
end
```

### **Next Steps for Enhancement**

To further develop and improve the **Card Selection System**, here are some planned enhancements:

#### **Next Steps**:
- [ ] **Enhanced Visual Feedback**: Add animations or effects when selecting or placing a card for more dynamic interaction.
- [ ] **Card Details Display**: Display detailed stats for the selected card on-screen, such as attack and defense values.
- [ ] **Expanded Hand Size**: Allow players to carry more than 5 cards and implement scrolling through larger hands.
- [ ] **AI Hand Management**: Improve how the AI selects and places its cards to increase difficulty and challenge the player.

---

This roadmap will guide further development and refinement of the **Card Selection System** to enhance the gameplay experience and provide more strategic depth.

---

### **Conclusion**

The **Card Selection System** is a vital component of the game, adding strategy and player agency to every turn. As the player scrolls through cards, carefully choosing which one to place, the game offers greater tactical variety and excitement. Stay tuned for future updates as we continue to improve this system!

---
