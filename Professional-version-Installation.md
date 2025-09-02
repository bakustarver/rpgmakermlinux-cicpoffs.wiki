After payment, you can simply download the program.
![Знімок_20250517_114803](https://github.com/user-attachments/assets/a81aacb0-e79e-43dd-9885-2f00d36faa2b)


![Знімок_20250517_114849](https://github.com/user-attachments/assets/3bc22dea-4697-4425-b32e-15f612f72067)



# Downloading by using itch io key

If you want to automate updates and simplify installation, follow these instructions

### Get your itch io api key


Follow a link and copy your key

https://itch.io/user/settings/api-keys


![Знімок_20250211_093323](https://github.com/user-attachments/assets/259287af-20c8-477e-946c-fb88845bf880)
![Знімок_20250516_050850](https://github.com/user-attachments/assets/d076be5a-5655-4a99-9db6-0d39d86a847f)

Run the pro version installer in your terminal and paste the itch.io key in the window

```
wget -qO- "https://raw.githubusercontent.com/bakustarver/rpgmakermlinux-cicpoffs/refs/heads/main/proversion/proversion_install.sh" | bash 
```


![Знімок_20250516_055508](https://github.com/user-attachments/assets/70962007-99a5-4b87-bf76-ac12b062180a)

After clicking Ok - the pro version will be installed.


## Manual Setup Instructions

1. **Save your API key to the config file:**
   ```bash
   echo "YOURKEY" > "$HOME/.config/itchiokey.txt"
   ```

2. **Run a full update:**
   ```bash
   rpgmaker-linux --fullupdate
   ```




If you have purchased the program and added a key, you will be able to update automatically to the new version.


