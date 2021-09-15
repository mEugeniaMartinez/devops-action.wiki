# Gestión de usuarios 
## :busts_in_silhouette: Parámetros de usuario 
Los usuarios se componen de:
   * Nombre (*name*)
   * Apellido (*familyName*)
   * Identificador de usuario (*userId*)
   * Lista de Fracciones (*List\<Fraction>*)

userId | name | familyName | fractions
-- | -- | -- | --
1 | Oscar | Fernandez | fractions1
2 | Ana| Blanco | fractions2
3 | Oscar| López| fractions3

### :1234: Fracciones 
Las fracciones se componen de numerador (*numerator*) y denominador (*denominator*)

Lista de Fraciones | Numerador | Denominador
-- | -- | --
fractions1 | 0 | 1
fractions1 | 1 | 1
fractions1 | 2 | 1
fractions2 | 2 | 1
fractions2 | -1 | 5
fractions2 | 2 | 4
fractions2 | 4 | 3

## :mag: Búsquedas
Se tendrán que realizar varias búsquedas:
- [ ] findUserFamilyNameByUserNameDistinct
- [ ] findFractionNumeratorByUserFamilyName
- [ ] findUserFamilyNameByFractionDenominator

