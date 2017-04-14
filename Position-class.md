# Position class

## Sample use (ES6)

    import {Position, Board, Pawn, Knight, Bishop, Rook, Queen, King} from 'chess-lib-js';

    // We also could have use Position.fromFEN(Position.INITIAL_POSITION_FEN); in order to setup the start position.
    const myPosition = Position.fromFEN('rnbqkbnr/ppp1pppp/8/8/3pP3/5N1P/PPPP1PP1/RNBQKB1R b Kkq e3 0 3');

    myPosition.board.values[Board.RANK_2][Board.FILE_F]; // Is Pawn(true)
    myPosition.board.values[Board.RANK_5][Board.FILE_A]; // Is null : no piece
    myPosition.board.values[Board.RANK_8][Board.FILE_C]; // Is Bishop(false)

    myPosition.info.whiteTurn; // Is false
    myPosition.info.castleRights.whiteKingSide; // Is true
    myPosition.info.castleRights.whiteQueenSide; // Is false
    myPosition.info.castleRights.blackKingSide; // Is true
    myPosition.info.castleRights.blackQueenSide; // Is true
    myPosition.info.enPassantFile; // Is Board.FILE_E (Would be null if no en-passant file)
    myPosition.info.halfMovesNullityCount; // Is 0
    myPosition.info.moveNumber; // Is 3