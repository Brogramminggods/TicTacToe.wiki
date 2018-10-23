# Game logic
The entirety of the game functionality relays on two primary functions, _playerMove_ and _reset_, both of which are watched by event listeners. When any of the nine cells are clicked, the cell's coordinates are sent into _playerMove_ where the appropriate data is updated in accordance. _reset_ however is not only utilized via an event listener, but also within other functions. Note reset operates independently, but _playerMove_ heavily relies on other functions, which can all be found under _Logic_.

All JavaScript code can be found under _src_. _client_ holds _index.js_ where _playerMove_ and _reset_ are implemented and _logic_ holds every other function and their tests.

## Index
Index holds both _playerMove_ and _reset_, the primary functions of Tic Tac Toe. It also holds initializations and declarations of variables used throughout the system. Since helper functions are kept in _logic_ they must be referenced via _require()_. **Example: const hasWon = require("../logic/hasWon");**


### playerMove(int row, int col) 
_Activates when table cell is clicked, marks cell with current player and updates necessary values_

```
// ./src/client/index.js

function playerMove(row, col) {
  var moveMade = tictactoe(row, col, board, htmlBoard, moveNr);
  if(moveMade = true)
  {
    moveNr++;
    boardInsert(row, col, htmlBoard, moveNr);
    if(hasWon(board)) {
      increaseScore(xScore, yScore, moveNr);
      reset();
    }
    if(moveNr == 9)
    {
      console.log("Players, your game ended in a draw")
      reset();
    }
    setPlayerMove(playerTurnDisplay, moveNr);
}
  else{
    return;
  }
}
```

### reset()
_Resets the game board_
```
// ./src/client/index.js

function reset() {
	moveNr = 0;
	gameState = 0;
	board = [[0,0,0],[0,0,0],[0,0,0]]; 
	for(var i = 0; i < 9; i++) {
		htmlBoard[i].innerHTML = "";
	}
}
```
### Variables used for the game
* Int moveNr - _Kepps track of how many moves have been made_
* Int[][] board - _A 3X3 2D array to mark which player controls which point. 1 for player X and 2 for player O_
* Int[] htmlBoard _Array of size 9 representing each cell in the HTML document_
* Int xScore _How many games player X has won_
* Int yScore _How many games player O has won_
* char playerTurnDisplay _Represents who's player's turn it is. x for player X, o for player O

## Logic 
In order to keep the code structure as simple as possible the primary function _playerMove_ implements minimal logic and rather distributes it to other smaller functions. 

### boardInsert(int row, int col, int[][] htmlBoard, int moveNr)
_Changes the values of the table cells in the HDML document_
```
// ./src/logic/boardInsert.js

function boardInsert(row, col, htmlBoard, moveNr) {
    if((moveNr%2)+1 === 1){ 
    htmlBoard[((row * 3) + col)].innerHTML = "O";
    }
    else{
    htmlBoard[((row * 3) + col)].innerHTML = "X";  
    }  
}
```
### hasWon(int[] board)
_Checks if any of the win conditions are met_
```
// ./src/logic/hasWon.js

function hasWon(board) {	
	/** Assuming the default value is 0 and Array[col][row]*/
	// Vertical win conditions 
		   if ((board[0][0] === board[0][1]) && (board[0][0] === board[0][2]) && (board[0][0] !== 0)) {
		return true;
	} else if ((board[1][0] === board[1][1]) && (board[1][0] === board[1][2]) && (board[1][0] !== 0)) {
		return true;
	} else if ((board[2][0] === board[2][1]) && (board[2][0] === board[2][2]) && (board[2][0] !== 0)) {
		return true;
	
	// Horizontal win conditions
	} else if ((board[0][0] === board[1][0]) && (board[0][0] === board[2][0]) && (board[0][0] !== 0)) {
		return true;
	} else if ((board[0][1] === board[1][1]) && (board[0][1] === board[2][1]) && (board[0][1] !== 0)) {
		return true;
	} else if ((board[0][2] === board[1][2]) && (board[0][2] === board[2][2]) && (board[0][2] !== 0)) {
		return true;
		
	// Diagonal win conditions 
	} else if ((board[0][0] === board[1][1]) && (board[0][0] === board[2][2]) && (board[1][1] !== 0)) {
		return true;
	} else if ((board[2][0] === board[1][1]) && (board[2][0] === board[0][2]) && (board[1][1] !== 0)) {
		return true;
	}
	
	// All win conditions fail
	return false;
}
```
### setPlayerMove(char playerMoveDisplay, int moveNr)
_Changes the display in the HTML document describing which player's turn it is_
```
// ./src/logic/setPlayerMove.js

function setPlayerMove(playerMoveDisplay, moveNr) {
    if((moveNr%2+1) == 1)
    {
        document.getElementById('playerTurnDisplay').innerHTML = "X, it's your turn!";
        return;
    }
    else{
        document.getElementById('playerTurnDisplay').innerHTML = "Y, it's your turn!";
        return;
    }
}
```
### increaseScore(int xScore, int yScore, int moveNr)
_Updates the score of the winner_
```
// ./src/logic/increaseScore.js

{
    if((moveNr%2+1) == 1)
    {
        yScore.innerHTML++;
        return;
    }
    else{
        xScore.innerHTML++;
        return;
    }
}
```
### sumOf2D(int[] board)
_Calculates the sum of every played cell_
```
// ./src/logic/sumOf2D.js

    sumOf2D(board)
{
    var sum = 0;
    for(i = 0; i<board.length; i++)
    {
        for(j = 0; j<board[i].length; j++)
        {
            sum = sum + board[i][j];
        }
    }
    return sum;
}
```
### tictactoe(int row, int col, int[] board, int[][] htmlBoard, int moveNr)
_Marks the coordinates in the 2D array board. Marks 1 for player X and 2 for player O_
```
// ./src/logic/tictactoe.js

var tictactoe = function tictactoe(row, col, board, htmlBoard, moveNr){
if(board[row][col] === 0){
    if(moveNr % 2 === 0) {
        // X's move
        
        board[row][col] = 1;
    } else {
        // O's move
        board[row][col] = 2;
    }
    moveNr++;
    return true;
}
    return false;
}
```
### computerMove(int[] board, char xOrO)
_Highly complex computer AI for player to play against_
```
// ./src/logic/ComputerLogic.js

var computerMove = function(board, xOrO){
    while(true){
        var row = Math.floor(Math.random() * 3); 
        var col = Math.floor(Math.random() * 3); 
        if(board[row][col] == 0)
        {
            board[row][col] = xOrO;
            return board;
        }
    }
}
```