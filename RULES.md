# ⛓ Madrasi Chess — Rules

A classic fairy-chess variant (invented by Abdul Jabbar Karwatkar) with a paralysis rule: a
piece **attacked by an enemy piece of the same type** is frozen and loses all its powers.

## The Board
Standard 8×8 board, standard start, standard movement — pawns, knights, bishops, rooks,
queens, kings, plus castling, en passant, and promotion.

## Paralysis
- A piece is **paralyzed** when it is observed (attacked) by an **enemy piece of the exact same
  type**: rook↔rook, knight↔knight, bishop↔bishop, queen↔queen, pawn↔pawn.
- A paralyzed piece **cannot move, cannot capture, and cannot give check** (shown greyed-out
  with a ⛓ icon).
- Paralysis is **mutual** — both same-type pieces freeze each other.
- It lifts the instant the observing enemy piece moves away, is blocked, or is captured.
- **Pawns** observe each other only along their capture diagonals.

## Kings
**Kings are immune** — they can never be paralyzed (standard Madrasi).

## How to Win
**Checkmate**, as in normal chess. But because a paralyzed piece can't guard a square or give
check, you can defend by **paralyzing an attacker**, or mate by neutralizing a king's defenders.

## Draws
Stalemate, threefold repetition, or the 50-move rule.

## The Bot
A ~1000-rated bot that plays legal Madrasi moves (paralyzed pieces are inert), with human-like
imperfection.
