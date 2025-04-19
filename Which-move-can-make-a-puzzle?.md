## Initial position selection

After the game was analyzed, all the moves can be broken down in different categories. For our purposes, we will look only at blunders. They can also be different kinds: a significant loss of the advantage (3.86 → -0.21) (this also implies falling into a forced checkmate) and losing a sequence of moves proved to be leading into a win. Due to our variant's nature, it's much easier to make puzzles out of the second kind. A win is a straight forward idea everyone can understand, meanwhile the first kind might have a solution beyond human comprehension.

Games on Lichess are the main source of possible puzzles. The website provides analysis in the next format:
```pgn
[Event "Weekly Antichess Team Battle"]
[Site "https://lichess.org/t6FYl1m6"]
[Date "2025.04.19"]
[White "AlwaysPlayTooSlow"]
[Black "aleksschtin"]
[Result "1-0"]
[GameId "t6FYl1m6"]
[UTCDate "2025.04.19"]
[UTCTime "16:15:43"]
[WhiteElo "2071"]
[BlackElo "2414"]
[WhiteRatingDiff "+11"]
[BlackRatingDiff "-10"]
[Variant "Antichess"]
[TimeControl "90+0"]
[ECO "?"]
[Termination "Normal"]
[Annotator "lichess.org"]

1. e3 { [%eval 2.49] } 1... b6?! { (2.49 → 3.86) Inaccuracy. b5 was best. } { [%eval 3.86] } (1... b5 2. Bxb5 Ba6 3. Bxd7 Nxd7 4. c4 Bxc4 5. Na3 Bxa2 6. Rxa2) 2. Ne2?? { (3.86 → -0.21) Blunder. Ba6 was best. } { [%eval -0.21] } (2. Ba6 Nxa6 3. Qf3 Nb8 4. Qxf7 Kxf7 5. b3 g6 6. Kf1 Bh6) 2... c5? { (-0.21 → 1.42) Mistake. d6 was best. } { [%eval 1.42] } (2... d6 3. Rg1) 3. b4? { (1.42 → 0.24) Mistake. c3 was best. } { [%eval 0.24] } (3. c3 d6) 3... cxb4 { [%eval -0.07] } 4. Nbc3?? { (-0.07 → -1.84) Blunder. Ba3 was best. } { [%eval -1.84] } (4. Ba3 bxa3) 4... bxc3 { [%eval -2.05] } 5. Nxc3 { [%eval -2.07] } 5... a5?! { (-2.07 → -1.46) Inaccuracy. Qc7 was best. } { [%eval -1.46] } (5... Qc7 6. Ba6) 6. Bb5?? { (-1.46 → Mate in 15) Checkmate is now unavoidable. Ne2 was best. } { [%eval #-15] } (6. Ne2) 6... Qc7?? { (Mate in 15 → -1.26) Lost forced checkmate sequence. d5 was best. } { [%eval -1.26] } (6... d5 7. Nxd5 Qxd5 8. Bxe8 Qxg2 9. Bxf7 Qxh2 10. Rxh2 g5 11. Bxg8 Rxg8 12. Rxh7) 7. Bxd7 { [%eval -1.46] } 7... Qxc3 { [%eval -1.38] } 8. dxc3?? { (-1.38 → -6.43) Blunder. Bxc8 was best. } { [%eval -6.43] } (8. Bxc8 Qxe3) 8... Bxd7 { [%eval -5.93] } 9. Qxd7 { [%eval -6.26] } 9... Kxd7 { [%eval -6.19] } 10. Kd2 { [%eval -6.22] } 10... e6?! { (-6.22 → -4.34) Inaccuracy. a4 was best. } { [%eval -4.34] } (10... a4 11. Rg1) 11. a3? { (-4.34 → -8.90) Mistake. Ba3 was best. } { [%eval -8.9] } (11. Ba3) 11... Bxa3 { [%eval -8.37] } 12. Rxa3 { [%eval -8.23] } 12... Nc6 { [%eval -7.24] } 13. Rxa5 { [%eval -6.96] } 13... bxa5 { [%eval -6.77] } 14. e4 { [%eval -6.59] } 14... Nd4?! { (-6.59 → -4.76) Inaccuracy. Nb8 was best. } { [%eval -4.76] } (14... Nb8 15. c4) 15. cxd4 { [%eval -4.1] } 15... e5 { [%eval -3.92] } 16. dxe5 { [%eval -4.03] } 16... Ne7 { [%eval -3.53] } 17. e6 { [%eval -2.56] } 17... fxe6 { [%eval -3.76] } 18. Kc3?? { (-3.76 → Mate in 9) Checkmate is now unavoidable. Kd3 was best. } { [%eval #-9] } (18. Kd3 h6) 18... Rae8?? { (Mate in 9 → Mate in 8) Lost forced checkmate sequence. g5 was best. } { [%eval #8] } (18... g5 19. Bxg5 Kc7 20. Bxe7 Kd6 21. Bxd6 e5 22. Bxe5 Rac8 23. Bxh8 Rxc3 24. Bxc3) 19. Kb4 { [%eval #8] } 19... axb4 { [%eval #7] } 20. c3 { [%eval #7] } 20... bxc3 { [%eval #6] } 21. Bd2 { [%eval #6] } 21... cxd2 { [%eval #5] } 22. Re1 { [%eval #5] } 22... dxe1=K { [%eval #3] } 23. h3 { [%eval #3] } 23... Kxf2 { [%eval #2] } 24. g3 { [%eval #2] } 24... Kxg3 { [%eval #1] } 25. e5 { [%eval #1] } 25... Kxh3# { Game ends by variant rule. } 1-0
```

Moves, described above, can be easily found here: `6... Qc7?? { (Mate in 15 → -1.26) Lost forced checkmate sequence. d5 was best. }`. Using only this key phrase, we can skip all the steps of determining if the move was bad and what changed. 