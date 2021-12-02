**Afin d'ajouter des log il faut ajouter les using suivant :**

`using Microsoft.Extensions.Logging;`
`using Uno.Extensions;`

Il faut ensuite taper le code suivant pour afficher un log : **(il faut récupéré la classe mère : MainPage)**

` this.Log().LogInformation("Le text que tu veux");`