Il faut instantier un object de la class **ContentDialog** :


***


* [Documentation boite de dialogue](https://docs.microsoft.com/fr-fr/windows/apps/design/controls/dialogs-and-flyouts/dialogs)
* [Documentation ContentDialog](https://docs.microsoft.com/fr-fr/uwp/api/Windows.UI.Xaml.Controls.ContentDialog?view=winrt-22000)


***


        private async void DisplayNoWifiDialog()
        {
            ContentDialog noWifiDialog = new ContentDialog
            {
                Title = "No wifi connection",
                Content = "Check your connection and try again.",
                CloseButtonText = "Ok"
            };

            ContentDialogResult result = await noWifiDialog.ShowAsync();
        }

![](https://github.com/Scyruss/Uno/blob/main/WebImage/Boite_De_Liagog.PNG)