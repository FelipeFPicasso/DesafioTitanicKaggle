| Técnica | Precisão `False` | Revocação `False` | F1 `False` | Precisão `True` | Revocação `True` | F1 `True` |
|:----------------------|-------:|-------:|-------:|-------:|-------:|-------:|
| Regressão Logística | 0,759 | 0,744 | 0,751 | 0,743 | 0,758 | 0,750 |
| LightGBM (boosting de árvores) | 0,790 | 0,786 | 0,788 | 0,782 | 0,787 | 0,784 |
| SVM (kernel RBF) | 0,781 | 0,784 | 0,783 | 0,778 | 0,775 | 0,777 |
| Rede Neural (MLP) | 0,777 | 0,824 | 0,800 | 0,808 | 0,758 | 0,782 |
| Ensemble (votação suave) | 0,784 | 0,793 | 0,788 | 0,786 | 0,777 | 0,781 |
| k-NN (vizinhos mais próximos) | 0,747 | 0,814 | 0,779 | 0,790 | 0,718 | 0,752 |
| MLP + limiar ajustado | 0,759 | 0,837 | 0,796 | 0,814 | 0,728 | 0,769 |
| Stacking (regressão logística) | 0,791 | 0,801 | 0,796 | 0,793 | 0,783 | 0,788 |
