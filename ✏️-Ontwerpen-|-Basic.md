Bij alle basic layouts **behalve** layout 2 gebruik ik grid. 

Bij al deze grid layouts is de opzet het zelfde. Ik gebruik de property ```display: grid``` om aan te geven dat het om een grid gaat. Daarna gebruik ik de property ```grid-template``` om de vorm aan de grid te geven. Hierbij werk ik met procenten en viewheight.

Met ```grid-template``` bepaal ik de grid door van links naar rechts aan te geven welk element waar moet staan. Dit gaat laag voor laag, van boven naar beneden. Met de procenten en vh geef ik aan hoe hoog en of breed elementen moeten zijn.

Voorbeeld:
```css
        #basic-layout-9 {
         display: grid;
         grid-template:
                    "header nav" 20% 
                    "main main" 150vh
                    "footer footer" 20% / 20%;
       }
```
      
Layout 2 is de enige layout waar ik flexbox heb gebruikt. Omdat alles onder elkaar staat, volstaat enkel ```display: block```. Dit zorgt ervoor dat alle elementen als bouwblokken onder elkaar komen te staan.

# Basic 1 | 📅 2-10-2023

![IMG_0917](https://github.com/itsValyria/layout-in-css/assets/76444716/a55abc19-5440-48a8-93b4-4a0e2a8cbba7)

# Basic 2 | 📅 2-10-2023

![IMG_0918](https://github.com/itsValyria/layout-in-css/assets/76444716/251c9167-868c-4d95-b231-f6d955d88c34)

# Basic 3 | 📅 2-10-2023

![IMG_0919](https://github.com/itsValyria/layout-in-css/assets/76444716/61311e89-12a6-4cfa-bcbc-25f37e62d1c1)

# Basic 4 | 📅 2-10-2023

![IMG_0920](https://github.com/itsValyria/layout-in-css/assets/76444716/b5195510-528b-4053-bcf4-54cd100b5d6d)

# Basic 5 | 📅 2-10-2023

![IMG_0921](https://github.com/itsValyria/layout-in-css/assets/76444716/b747ca74-b806-4d72-b8c2-d07af5b3891f)

# Basic 6 | 📅 2-10-2023

![IMG_0922](https://github.com/itsValyria/layout-in-css/assets/76444716/80244b3c-e2af-4fa2-af60-6ae9c30967a3)

# Basic 7 | 📅 2-10-2023

![IMG_0923](https://github.com/itsValyria/layout-in-css/assets/76444716/9022f05a-a455-4488-ad21-1987ab4abc1b)

# Basic 8 | 📅 2-10-2023

![IMG_0924](https://github.com/itsValyria/layout-in-css/assets/76444716/7662174f-a9b8-4b42-b960-61355619fcb9)

# Basic 9 | 📅 2-10-2023

![IMG_0925](https://github.com/itsValyria/layout-in-css/assets/76444716/bdaacb89-eafa-4ea2-912b-666a9f069518)
