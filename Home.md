[Chess puzzles](https://lichess.org/training) involves finding the best possible solution in a given chess position. These puzzles are often shared as position images in social media. The solvers try to solve them in their mind and check with posters of puzzle or engines to validate. To analyze these games in a board to solve the puzzle or to validate the puzzle answer with engine, users currently have to manually edit the board in any chess analysis app such as https://lichess.org/editor. This is a time consuming job to enter each piece position in the board and demotivates them from checking the solution. Instead, they should be validating the solution with the image itself. In this project, we convert the given image containing chess puzzle into PGN format that can be loaded into the editors. We try to use deep learning and try to identify the pieces and their squares. This can be treated as object detection as we need to identify both position as well as piece type. Also color of the piece has to be identified. An end to end deep learning algorithm such as YOLO can be preferred.

Example puzzle image:  
![image](https://user-images.githubusercontent.com/35403132/162635878-4d61a5ae-a731-4f14-9890-c1455ec60203.png)


Challenges: 
1) Both real time phyisical boards and online 2D boards can be possible for puzzles. For the scope of the project, only online 2D boards will be considered initially.
2) Pieces and boards can be of different colors - like black and white, brown and white, green and white etc. Also board and piece sizes vary with image sizes.

Proposed data collection:
1) Lichess has lot of open chess positions data available - games as well as puzzles. Apis are available as well for this data. Check https://database.lichess.org/#puzzles for more details. 
2) Lichess also has different board and piece themes available. We can use these themes and puzzles to generate a large amount of chess position images with different colors.

