Welcome to the MatrizConfusao wiki!

Script para resolução de matriz de confusão!

import numpy as np

# 1 para grávida, 0 para não grávida
valores_reais    = [1, 0, 1, 0, 0, 0, 1, 0, 1, 0]
valores_preditos = [1, 0, 0, 1, 0, 0, 1, 1, 1, 0]

def get_confusion_matrix(reais, preditos, labels):
    """
    Uma função que retorna a matriz de confusão para uma classificação binária
    
    Args:
        reais (list): lista de valores reais
        preditos (list): lista de valores preditos pelo modelos
        labels (list): lista de labels a serem avaliados.
            É importante que ela esteja presente, pois usaremos ela para entender
            quem é a classe positiva e quem é a classe negativa
    
    Returns:
        Um numpy.array, no formato:
            numpy.array([
                [ tp, fp ],
                [ fn, tn ]
            ])
    """
    # não implementado
    if len(labels) > 2:
        return None

    if len(reais) != len(preditos):
        return None
    
    # considerando a primeira classe como a positiva, e a segunda a negativa
    true_class = labels[0]
    negative_class = labels[1]

    # valores preditos corretamente
    tp = 0
    tn = 0
    
    # valores preditos incorretamente
    fp = 0
    fn = 0
    
    for (indice, v_real) in enumerate(reais):
        v_predito = preditos[indice]

        # se trata de um valor real da classe positiva
        if v_real == true_class:
            tp += 1 if v_predito == v_real else 0
            fp += 1 if v_predito != v_real else 0
        else:
            tn += 1 if v_predito == v_real else 0
            fn += 1 if v_predito != v_real else 0
    
    return np.array([
        # valores da classe positiva
        [ tp, fp ],
        # valores da classe negativa
        [ fn, tn ]
    ])

get_confusion_matrix(reais=valores_reais, preditos=valores_preditos, labels=[1,0])
# array([[3, 1], [2, 4]])

#valores 
tp = 3 
fp = 1
fn = 2
tn = 4

#calculo acuracia
acuracia = ((tp + fp) / tp + fp + fn + tn)
acuracia

#Recall variavel 1
recall1 = (tp / (tp + fp))
recall1

#recall variavel 2
recall2 = (tn / (tn + fn))
recall2

#precisao variavel 1
precisão1 = (tp / (tp + fn))
precisão1

#precisao variavel 2
precisão2 = (tn / (tn + fp))
precisão2

#calculo F1 variavel 1
F1_variavel1 = (2*precisão1*recall1/precisão1*recall1)

#calculo F1 variavel 2
F1_variavel2 = (2*precisão2*recall2/precisão2*recall2)