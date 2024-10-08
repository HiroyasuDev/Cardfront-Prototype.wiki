### Expanded Card Selection System

To implement a **Card Selection System** that allows the player to browse through available cards in their hand before placing one, we need to add a few enhancements to the existing code.

Here’s the plan:

1. **Track the selected card in the player's hand**: The player should be able to move left or right through the available cards.
2. **Visual feedback for card selection**: Show which card is currently selected.
3. **Place the selected card**: When the player presses the appropriate button, place the currently selected card on the grid.
4. **Update the player's card deck**: Remove the card from the hand once it is placed.

### Step-by-Step Expansion:

#### 1. Add Variables for Card Selection
We'll track the index of the selected card and the number of remaining cards in the player’s hand.

```lua
selected_card_index = 1  -- Index for currently selected card
```

#### 2. Update the Input Handling for Card Selection

We’ll allow the player to use the **left** and **right** buttons to switch between cards in their hand.

```lua
function handle_input()
    -- Move the cursor with D-Pad buttons (PICO-8 controller buttons or arrow keys)
    if btnp(0) then cursor_x = max(1, cursor_x - 1) end  -- Left
    if btnp(1) then cursor_x = min(grid_size, cursor_x + 1) end  -- Right
    if btnp(2) then cursor_y = max(1, cursor_y - 1) end  -- Up
    if btnp(3) then cursor_y = min(grid_size, cursor_y + 1) end  -- Down

    -- Select a card with left (A) or right (D)
    if btnp(0) then selected_card_index = max(1, selected_card_index - 1) end  -- Previous card
    if btnp(1) then selected_card_index = min(#player_cards, selected_card_index + 1) end  -- Next card

    -- Place the card with X (🅾) or X key
    if selected_card == nil and btnp(5) then
        selected_card = player_cards[selected_card_index]
        place_card(selected_card, cursor_x, cursor_y)
        -- Remove the card from the player's hand after placing it
        del(player_cards, selected_card)
        selected_card = nil  -- Reset after placing
        switch_turn()  -- End the player's turn
    end
end
```

In this code:
- **`btnp(0)`** and **`btnp(1)`** allow switching between cards.
- The card is removed from the player's hand once placed, using the **`del()`** function to remove the card from the `player_cards` array.

#### 3. Draw the Selected Card

We’ll also display the selected card near the grid so the player can see it before placing it.

Modify the `draw_grid()` function to show the selected card above the grid:

```lua
function draw_grid()
    -- Calculate the offset to center the grid
    local grid_offset_x = (128 - (grid_size * cell_size)) / 2
    local grid_offset_y = (128 - (grid_size * cell_size)) / 2

    for x = 1, grid_size do
        for y = 1, grid_size do
            -- Adjust x_pos and y_pos to center the grid
            local x_pos = grid_offset_x + (x - 1) * cell_size
            local y_pos = grid_offset_y + (y - 1) * cell_size

            -- Draw grid cell
            rect(x_pos, y_pos, x_pos + cell_size - 1, y_pos + cell_size - 1, 7)

            -- Draw the card if it's in this cell
            local card = grid[x][y]
            if card ~= nil then
                draw_card(card, x_pos, y_pos)
            end
        end
    end

    -- Draw the selected card above the grid
    if #player_cards > 0 then
        local selected_card = player_cards[selected_card_index]
        draw_card(selected_card, grid_offset_x + 32, grid_offset_y - cell_size)
        print("Selected card", grid_offset_x + 40, grid_offset_y - 40, 7)
    end

    -- Highlight the cursor position
    local cursor_x_pos = grid_offset_x + (cursor_x - 1) * cell_size
    local cursor_y_pos = grid_offset_y + (cursor_y - 1) * cell_size
    rect(cursor_x_pos, cursor_y_pos, cursor_x_pos + cell_size - 1, cursor_y_pos + cell_size - 1, 12) -- Highlight color
end
```

#### 4. Modify the Player Cards Array

Make sure that after placing a card, it's removed from the player's hand. This ensures the player cannot place the same card twice.

```lua
function place_card(card, x, y)
    if x >= 1 and x <= grid_size and y >= 1 and y <= grid_size then
        if grid[x][y] == nil then
            grid[x][y] = card
            check_and_flip(card, x, y)  -- Flip adjacent cards if possible
            del(player_cards, card)  -- Remove card from the player's hand
        end
    else
        print("out of bounds: x=" .. x .. ", y=" .. y)
    end
end
```

---

### Final Expanded Code:

```lua
grid_size = 3
cell_size = 32  -- each grid cell is 32x32 pixels
selected_card_index = 1  -- Index for currently selected card

-- game state variables
grid = {}
current_player = 0  -- 0 for player, 1 for opponent
selected_card = nil -- the currently selected card

-- cursor position on the grid
cursor_x = 1  -- start at the top-left of the grid (1,1)
cursor_y = 1

-- initialize the grid (3x3)
function init_grid()
    for x = 1, grid_size do
        grid[x] = {}
        for y = 1, grid_size do
            grid[x][y] = nil  -- empty cells at start
        end
    end
end

-- function to create a card
function create_card(top, right, bottom, left, owner)
    return { top = top, right = right, bottom = bottom, left = left, owner = owner }
end

-- example cards for player and opponent
player_cards = {
    create_card(5, 3, 2, 6, 0),
    create_card(4, 4, 6, 2, 0),
    create_card(3, 5, 4, 3, 0)
}

opponent_cards = {
    create_card(4, 6, 3, 1, 1),
    create_card(6, 2, 5, 4, 1),
    create_card(2, 5, 3, 6, 1)
}

-- place a card on the grid at position (x, y)
function place_card(card, x, y)
    if x >= 1 and x <= grid_size and y >= 1 and y <= grid_size then
        if grid[x][y] == nil then
            grid[x][y] = card
            check_and_flip(card, x, y)  -- flip adjacent cards if possible
            del(player_cards, card)  -- Remove card from the player's hand
        end
    else
        print("out of bounds: x=" .. x .. ", y=" .. y)
    end
end

-- check and flip adjacent cards
function check_and_flip(card, x, y)
    -- flipping logic
end

-- draw the grid and highlight cursor
function draw_grid()
    -- grid drawing logic
    
    -- Draw the selected card above the grid
    if #player_cards > 0 then
        local selected_card = player_cards[selected_card_index]
        draw_card(selected_card, grid_offset_x + 32, grid_offset_y - cell_size)
        print("Selected card", grid_offset_x + 40, grid_offset_y - 40, 7)
    end

    -- Highlight cursor logic
end

-- draw a single card
function draw_card(card, x, y)
    -- card drawing logic
end

-- handle input for grid movement and card placement in pico-8
function handle_input()
    -- Cursor movement
    if btnp(0) then selected_card_index = max(1, selected_card_index - 1) end  -- Previous card
    if btnp(1) then selected_card_index = min(#player_cards, selected_card_index + 1) end  -- Next card

    -- Place the card with X (🅾) or X key
    if selected_card == nil and btnp(5) then
        selected_card = player_cards[selected_card_index]
        place_card(selected_card, cursor_x, cursor_y)
        selected_card = nil  -- Reset after placing
    end
end

-- initialize the game
function _init()
    init_grid()
end

-- update the game state each frame
function _update()
    handle_input()
end

-- draw the game state each frame
function _draw()
    cls()
    draw_grid()
end
```

---

### Summary:
- **Card Selection System**: Players can now use the left and right buttons to browse through cards in their hand.
- **Visual Feedback**: The

 selected card is displayed above the grid before placement.
- **Card Placement**: Once a card is placed, it is removed from the player's hand.

This expansion adds more strategic depth to the game, allowing players to choose which card to place on the board. Let me know if you'd like to add anything else!