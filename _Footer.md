import movimiento, pice
#blancas = mayusculas , negras = minusculas
tablero_ajedrez = [
    [' ','a','b', 'c', 'd', 'e', 'f', 'g', 'h'],
    [1, 'R', 'N', 'B', 'Q', 'K', 'B', 'N', 'R'],
    [2, 'P', 'P', 'P', 'P', 'P', 'P', 'P', 'P'],
    [3, '.', '.', '.', '.', '.', '.', '.', '.'],
    [4, '.', '.', '.', '.', '.', '.', '.', '.'],
    [5, '.', '.', '.', '.', '.', '.', '.', '.'],
    [6, '.', '.', '.', '.', '.', '.', '.', '.'],
    [7, 'p', 'p', 'p', 'p', 'p', 'p', 'p', 'p'],
    [8, 'r', 'n', 'b', 'q', 'k', 'b', 'n', 'r'],
]
#validacion del movimiento del peon ----------
def peon_blancas (x):
    pos1_1, pos1_2, pos2_1, pos2_2 = movimiento.jugada_piece(x)
    piece_actual, piece_nueva = pice.piece(x)
    cambio = piece_nueva
    if pos1_1 == 2 and (pos2_1 == pos1_1 + 1 or pos2_1 == pos1_1 + 2) and pos2_2 == pos1_2 and cambio == '.':
        tablero_ajedrez[pos2_1][pos2_2] = tablero_ajedrez[pos2_1][pos2_2].replace(tablero_ajedrez[pos2_1][pos2_2],tablero_ajedrez[pos1_1][pos1_2])
        tablero_ajedrez[pos1_1][pos1_2] = tablero_ajedrez[pos1_1][pos1_2].replace(tablero_ajedrez[pos1_1][pos1_2],cambio)
    elif pos2_1 == pos1_1 + 1 and pos2_2 == pos1_2 and cambio == '.':
        tablero_ajedrez[pos2_1][pos2_2] = tablero_ajedrez[pos2_1][pos2_2].replace(tablero_ajedrez[pos2_1][pos2_2], tablero_ajedrez[pos1_1][pos1_2])
        tablero_ajedrez[pos1_1][pos1_2] = tablero_ajedrez[pos1_1][pos1_2].replace(tablero_ajedrez[pos1_1][pos1_2], cambio)
    elif cambio in ['p','r','n','q','k','b'] and pos2_1 == pos1_1 + 1 and pos2_2 in [pos1_2-1, pos1_2+1]:
        cambio = '.'
        tablero_ajedrez[pos2_1][pos2_2] = tablero_ajedrez[pos2_1][pos2_2].replace(tablero_ajedrez[pos2_1][pos2_2],tablero_ajedrez[pos1_1][pos1_2])
        tablero_ajedrez[pos1_1][pos1_2] = tablero_ajedrez[pos1_1][pos1_2].replace(tablero_ajedrez[pos1_1][pos1_2],cambio)
    else:
        print('Movimiento invalido')
    return tablero_ajedrez

def peon_negras (x):
    pos1_1, pos1_2, pos2_1, pos2_2 = movimiento.jugada_piece(x)
    piece_actual, piece_nueva = pice.piece(x)
    cambio = piece_nueva
    if pos1_1 == 7 and (pos2_1 == pos1_1 - 1 or pos2_1 == pos1_1 - 2) and pos2_2 == pos1_2 and cambio == '.':
        tablero_ajedrez[pos2_1][pos2_2] = tablero_ajedrez[pos2_1][pos2_2].replace(tablero_ajedrez[pos2_1][pos2_2],tablero_ajedrez[pos1_1][pos1_2])
        tablero_ajedrez[pos1_1][pos1_2] = tablero_ajedrez[pos1_1][pos1_2].replace(tablero_ajedrez[pos1_1][pos1_2],cambio)
    elif pos2_1 == pos1_1 - 1 and pos2_2 == pos1_2 and cambio == '.':
        tablero_ajedrez[pos2_1][pos2_2] = tablero_ajedrez[pos2_1][pos2_2].replace(tablero_ajedrez[pos2_1][pos2_2], tablero_ajedrez[pos1_1][pos1_2])
        tablero_ajedrez[pos1_1][pos1_2] = tablero_ajedrez[pos1_1][pos1_2].replace(tablero_ajedrez[pos1_1][pos1_2], cambio)
    elif cambio in ['P','N''B','Q','R','K'] and pos2_1 == pos1_1 - 1 and pos2_2 in [pos1_2-1, pos1_2+1]:
        cambio = '.'
        tablero_ajedrez[pos2_1][pos2_2] = tablero_ajedrez[pos2_1][pos2_2].replace(tablero_ajedrez[pos2_1][pos2_2],tablero_ajedrez[pos1_1][pos1_2])
        tablero_ajedrez[pos1_1][pos1_2] = tablero_ajedrez[pos1_1][pos1_2].replace(tablero_ajedrez[pos1_1][pos1_2],cambio)
    else:
        print('movimiento invalido')
    return tablero_ajedrez

def validez_torre(x):
    pos1_1, pos1_2, pos2_1, pos2_2 = movimiento.jugada_piece(x)
    piece_actual, piece_nueva = pice.piece(x)
    suma = 0
    contador = 0
    if pos1_2 < pos2_2:
        for i in range(pos1_2+1, pos2_2):
            contador += 1
            if tablero_ajedrez[pos1_1][i] == '.':
                suma += 1
    elif pos1_2 > pos2_2:
        for i in range(pos2_2+1, pos1_2):
            contador += 1
            if tablero_ajedrez[pos1_1][i] == '.':
                suma += 1
    elif pos1_1 < pos2_1:
        for i in range(pos1_1 + 1, pos2_1):
            contador += 1
            if tablero_ajedrez[i][pos1_2] == '.':
                suma += 1
    elif pos1_1 > pos2_1:
        for i in range(pos2_1 + 1, pos1_1):
            contador += 1
            if tablero_ajedrez[i][pos1_2] == '.':
                suma += 1
    cambio = piece_nueva
    cond_enorroque = 0
    if pos2_2 == pos1_2 and suma == contador and cambio not  in ['P','R','N','B','Q','K'] and piece_actual == 'R':
        if cambio in ['p','r','b','n','q','k']:
            cambio = '.'
        tablero_ajedrez[pos2_1][pos2_2] = tablero_ajedrez[pos2_1][pos2_2].replace(tablero_ajedrez[pos2_1][pos2_2],tablero_ajedrez[pos1_1][pos1_2])
        tablero_ajedrez[pos1_1][pos1_2] = tablero_ajedrez[pos1_1][pos1_2].replace(tablero_ajedrez[pos1_1][pos1_2],cambio)
    elif pos2_1 == pos1_1 and suma == contador and cambio not  in ['P','R','N','B','Q','K'] and piece_actual == 'R':
        if cambio in ['p','r','b','n','q','k']:
            cambio = '.'
        tablero_ajedrez[pos2_1][pos2_2] = tablero_ajedrez[pos2_1][pos2_2].replace(tablero_ajedrez[pos2_1][pos2_2],tablero_ajedrez[pos1_1][pos1_2])
        tablero_ajedrez[pos1_1][pos1_2] = tablero_ajedrez[pos1_1][pos1_2].replace(tablero_ajedrez[pos1_1][pos1_2],cambio)
    elif pos2_1 == pos1_1 and suma == contador and cambio not  in ['p','r','n','b','q','k'] and piece_actual == 'r':
        if cambio in ['P','R','B','N','Q','K']:
            cambio = '.'
        tablero_ajedrez[pos2_1][pos2_2] = tablero_ajedrez[pos2_1][pos2_2].replace(tablero_ajedrez[pos2_1][pos2_2],tablero_ajedrez[pos1_1][pos1_2])
        tablero_ajedrez[pos1_1][pos1_2] = tablero_ajedrez[pos1_1][pos1_2].replace(tablero_ajedrez[pos1_1][pos1_2],cambio)
    elif pos2_2 == pos1_2 and suma == contador and cambio not  in ['p','r','n','b','q','k'] and piece_actual == 'r':
        if cambio in ['P','R','B','N','Q','K']:
            cambio = '.'
        tablero_ajedrez[pos2_1][pos2_2] = tablero_ajedrez[pos2_1][pos2_2].replace(tablero_ajedrez[pos2_1][pos2_2],tablero_ajedrez[pos1_1][pos1_2])
        tablero_ajedrez[pos1_1][pos1_2] = tablero_ajedrez[pos1_1][pos1_2].replace(tablero_ajedrez[pos1_1][pos1_2],cambio)
    else:
        print('Movimiento invalido')
    return tablero_ajedrez

def torre_enrroque (x):
    pos1_1, pos1_2, pos2_1, pos2_2 = movimiento.jugada_piece(x)
    piece_actual, piece_nueva = pice.piece(x)
    cambio = piece_nueva
    tablero_ajedrez[1][3] = tablero_ajedrez[1][3].replace(tablero_ajedrez[1][3],'K')
    tablero_ajedrez[1][5] = tablero_ajedrez[1][5].replace(tablero_ajedrez[1][5],'.')
    tablero_ajedrez[pos2_1][pos2_2] = tablero_ajedrez[pos2_1][pos2_2].replace(tablero_ajedrez[pos2_1][pos2_2],tablero_ajedrez[pos1_1][pos1_2])
    tablero_ajedrez[pos1_1][pos1_2] = tablero_ajedrez[pos1_1][pos1_2].replace(tablero_ajedrez[pos1_1][pos1_2], cambio)
    return tablero_ajedrez

def alfil (x):
    pos1_1, pos1_2, pos2_1, pos2_2 = movimiento.jugada_piece(x)
    piece_actual, piece_nueva = pice.piece(x)
    cambio = piece_nueva
    cond_1 = abs(pos2_1 - pos1_1)
    cond_2 = abs(pos2_2 - pos1_2)
    suma = 0
    contador = 0
    if pos1_2 > pos2_2 and pos1_1 > pos2_1:
        for i in range(1, cond_2):
            suma += 1
            if tablero_ajedrez[pos1_1 - i][pos1_2 - i] == '.':
                contador += 1
    elif pos1_2 < pos2_2 and pos1_1 < pos2_1:
        for i in range(1, cond_2):
            suma += 1
            if tablero_ajedrez[pos1_1 + i][pos1_2 + i] == '.':
                contador += 1
    elif pos1_1 < pos2_1 and pos1_2 > pos2_2:
        for i in range(1, cond_2):
            suma += 1
            if tablero_ajedrez[pos1_1 + i][pos1_2 - i] == '.':
                contador += 1
    elif pos1_1 > pos2_1 and pos1_2 < pos2_2:
        for i in range(1, cond_2):
            suma += 1
            if tablero_ajedrez[pos1_1 - i][pos1_2 + i] == '.':
                contador += 1
    if cond_1 == cond_2 and contador == suma and piece_actual == 'B':
        if cambio == '.':
            tablero_ajedrez[pos2_1][pos2_2] = tablero_ajedrez[pos2_1][pos2_2].replace(tablero_ajedrez[pos2_1][pos2_2],tablero_ajedrez[pos1_1][pos1_2])
            tablero_ajedrez[pos1_1][pos1_2] = tablero_ajedrez[pos1_1][pos1_2].replace(tablero_ajedrez[pos1_1][pos1_2],cambio)
        elif cambio in ['p','r','n','q','k','b']:
            cambio = '.'
            tablero_ajedrez[pos2_1][pos2_2] = tablero_ajedrez[pos2_1][pos2_2].replace(tablero_ajedrez[pos2_1][pos2_2],tablero_ajedrez[pos1_1][pos1_2])
            tablero_ajedrez[pos1_1][pos1_2] = tablero_ajedrez[pos1_1][pos1_2].replace(tablero_ajedrez[pos1_1][pos1_2],cambio)
        else:
            print('p invalido')
    elif cond_1 == cond_2 and contador == suma and piece_actual == 'b':
        if cambio == '.':
            tablero_ajedrez[pos2_1][pos2_2] = tablero_ajedrez[pos2_1][pos2_2].replace(tablero_ajedrez[pos2_1][pos2_2], tablero_ajedrez[pos1_1][pos1_2])
            tablero_ajedrez[pos1_1][pos1_2] = tablero_ajedrez[pos1_1][pos1_2].replace(tablero_ajedrez[pos1_1][pos1_2], cambio)
        elif cambio in ['P','R','N','B','Q','K']:
            cambio = '.'
            tablero_ajedrez[pos2_1][pos2_2] = tablero_ajedrez[pos2_1][pos2_2].replace(tablero_ajedrez[pos2_1][pos2_2], tablero_ajedrez[pos1_1][pos1_2])
            tablero_ajedrez[pos1_1][pos1_2] = tablero_ajedrez[pos1_1][pos1_2].replace(tablero_ajedrez[pos1_1][pos1_2], cambio)
        else:
            print('p invalido')
    else:
        print('invalido')
    return tablero_ajedrez

def validez_reyna(x):
    pos1_1, pos1_2, pos2_1, pos2_2 = movimiento.jugada_piece(x)
    piece_actual, piece_nueva = pice.piece(x)
    cambio = piece_nueva

    def casillas_entre_puntos_horizontal(y, x1, x2):
        return [tablero_ajedrez[y][i] for i in range(min(x1, x2) + 1, max(x1, x2))]

    def casillas_entre_puntos_vertical(x, y1, y2):
        return [tablero_ajedrez[i][x] for i in range(min(y1, y2) + 1, max(y1, y2))]

    def casillas_entre_puntos_diagonal(x1, y1, x2, y2):
        dx = 1 if x2 > x1 else -1
        dy = 1 if y2 > y1 else -1
        puntos = []
        while (x1 + dx != x2) and (y1 + dy != y2):
            x1 += dx
            y1 += dy
            puntos.append(tablero_ajedrez[y1][x1])
        return puntos

    #horizontal
    if pos1_1 == pos2_1:
        if all([c == '.' for c in casillas_entre_puntos_horizontal(pos1_1, pos1_2, pos2_2)]):
            if (piece_actual.isupper() and piece_nueva not in 'PRNBQK') or (
                    piece_actual.islower() and piece_nueva not in 'prnbqk'):
                tablero_ajedrez[pos2_1][pos2_2], tablero_ajedrez[pos1_1][pos1_2] = tablero_ajedrez[pos1_1][pos1_2], '.'
            else:
                print('Movimiento invalido')
        else:
            print('Movimiento invalido')

    #vertical
    elif pos1_2 == pos2_2:
        if all([c == '.' for c in casillas_entre_puntos_vertical(pos1_2, pos1_1, pos2_1)]):
            if (piece_actual.isupper() and piece_nueva not in 'PRNBQK') or (
                    piece_actual.islower() and piece_nueva not in 'prnbqk'):
                tablero_ajedrez[pos2_1][pos2_2], tablero_ajedrez[pos1_1][pos1_2] = tablero_ajedrez[pos1_1][pos1_2], '.'
            else:
                print('Movimiento invalido')
        else:
            print('Movimiento invalido')

    #diagonal
    elif abs(pos1_1 - pos2_1) == abs(pos1_2 - pos2_2):
        if all([c == '.' for c in casillas_entre_puntos_diagonal(pos1_2, pos1_1, pos2_2, pos2_1)]):
            if (piece_actual.isupper() and piece_nueva not in 'PRNBQK') or (
                    piece_actual.islower() and piece_nueva not in 'prnbqk'):
                tablero_ajedrez[pos2_1][pos2_2], tablero_ajedrez[pos1_1][pos1_2] = tablero_ajedrez[pos1_1][pos1_2], '.'
            else:
                print('Movimiento invalido')
        else:
            print('Movimiento invalido')
    else:
        print('Movimiento invalido')

    return tablero_ajedrez


def validez_rey(x):
    pos1_1, pos1_2, pos2_1, pos2_2 = movimiento.jugada_piece(x)
    piece_actual, piece_nueva = pice.piece(x)
    cambio = piece_nueva

    #validar solo un movimeinto por casilla en todas las direcciones
    if abs(pos1_1 - pos2_1) <= 1 and abs(pos1_2 - pos2_2) <= 1:
        if piece_actual == 'K':
            if piece_nueva not in 'PRNBQK': #no puede comer piezas del mismo color
                tablero_ajedrez[pos2_1][pos2_2] = 'K'
                tablero_ajedrez[pos1_1][pos1_2] = '.'
            else:
                print('movimiento invalido')
        elif piece_actual == 'k':
            if piece_nueva not in 'prnbqk': #no puede comer piezas del mismo color
                tablero_ajedrez[pos2_1][pos2_2] = 'k'
                tablero_ajedrez[pos1_1][pos1_2] = '.'
            else:
                print('movimiento invalido')
    else:
        print('movimiento invalido')
    return tablero_ajedrez

