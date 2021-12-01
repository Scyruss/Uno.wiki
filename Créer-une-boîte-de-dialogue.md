Il faut instantier un object de la class **ContentDialog** :


***


* [Documentation boite de dialogue](https://docs.microsoft.com/fr-fr/windows/apps/design/controls/dialogs-and-flyouts/dialogs)
* [Documentation ContentDialog](https://docs.microsoft.com/fr-fr/uwp/api/Windows.UI.Xaml.Controls.ContentDialog?view=winrt-22000)
* [SemaphoreSlim Class](https://docs.microsoft.com/fr-fr/dotnet/api/system.threading.semaphoreslim?view=net-6.0)


***

**Boite de dialogue simple :**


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

**Boite de dialogue avec une question :**

      private async void DisplayDeleteFileDialog()
      {
           ContentDialog deleteFileDialog = new ContentDialog
          {
             Title = "Delete file permanently?",
             Content = "If you delete this file, you won't be able to recover it. Do you want to delete it?",
             PrimaryButtonText = "Delete",
             CloseButtonText = "Cancel"
          };

          ContentDialogResult result = await deleteFileDialog.ShowAsync();

          // Delete the file if the user clicked the primary button.
          /// Otherwise, do nothing.
          if (result == ContentDialogResult.Primary)
          {
             // Delete the file.
          }
          else
          {
          // The user clicked the CLoseButton, pressed ESC, Gamepad B, or the system back button.
         // Do nothing.
          }

      }
  