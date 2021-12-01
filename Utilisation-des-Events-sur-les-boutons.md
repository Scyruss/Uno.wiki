Les events sont aujourd'hui un peu **BUGED** il est impossible de double clicker sur un bouton et d'ajouter un **Event automatiquement**

[Lien UNO pour ce problème](https://platform.uno/docs/articles/get-started-wizard.html#event-handler-cannot-be-added-automatically)

Méthodes alternatives pour ajouter un Event : 

Code C# :

    public sealed partial class MainPage : Page
    { 
        public MainPage()
        {
            this.InitializeComponent();
        }

        private void MyClick()
        {

        }
    }


Code XAML du bouton :

`<Button Content="Button" Margin="274,65,0,0" VerticalAlignment="Top" Height="92" Width="201" Click="{x:Bind MyClick}" />`

**Deuxième solution écrire la fonction a la main 👍:**

void OnClick2(object sender, RoutedEventArgs e)
{
    btn2.Background = Brushes.Pink;
}
