### Création d'info bulles :

* [Documentation Microsoft](https://docs.microsoft.com/fr-fr/windows/apps/design/controls/tooltips)

### Récupéré la position de la souris lors d'un clic :

    private void Grid_PointerMoved(object sender, PointerRoutedEventArgs e)
    {
        PointerPoint point = e.GetCurrentPoint(mainGrid);
        var x = point.Position.X;
        var y = point.Position.Y;
    }