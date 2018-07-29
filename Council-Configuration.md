# Configuring your council

## conf.xml

Upon loading, the program automatically searches for an xml file called "conf.xml" from which it will load its settings. If you don't have a conf.xml file set up, or if you would like to see an example, you can always just download the default one and use it.

Inside the program itself you can also manually load a settings file, so you don't have to restart the program even if you need to change the settings.

Each conf.xml has four separate sections, which will be explained in more detail below

## Council And Topics
This section contains the display information needed for the program

Under the council element, the `<Name` element is used to specify the name that is displayed by the program while it is running.

You can also specify the different issues that your council will be debating upon in the topics, section, which looks something like this:

    <Topics>
      <Topic>Issue 1</Topic>
      <Topic>Issue 2</Topic>
      <Topic>Issue 3</Topic>
    </Topics>

You can specify any number of topics that you'd like, and you will be able to select from all of them from inside the program

## Countries
This section contains all the data for the different countries, or delegations that will be available within your council.
Each country element looks something like this:

    <Country>
      <Name>Islamic Republic of Afghanistan</Name>
      <Shortf>Afghanistan</Shortf>
      <Observer>false</Observer>
      <P5Veto>false</P5Veto>
    </Country>

`<Name>` specifies the full name of that country, while `<Shortf>` gives the short form that is used to make selecting that delegation a lot easier.

`<Observer>`, when set to true, does exactly what it says and excludes them during substantive votes.
`<P5Veto>`, when set to true, gives that delegation veto powers, much like in the UNSC. Note that you can give any number of delegations the veto power, but by default it is given to the UK, US, Russia, France and China.

If you place a flag image file in the `flags` folder with the name you use in `<Shortf>`, the program will automatically display that flag when that delegation is making a speech.

However, some countries may have odd names that cannot be used as a file name, so to manually specify a flag file name to look for you use the `<AltName>` tag, just like with Ivory Coast.

    <Country>
      <Name>Republic of Côte d’Ivoire</Name>
      <Shortf>Côte d’Ivoire</Shortf>
      <AltName>Ivory Coast</AltName>	
      <Observer>false</Observer>
      <P5Veto>false</P5Veto>
    </Country>

Then, instead of looking for `Côte d’Ivoire.jpg"`, the program uses `Ivory Coast.jpg` instead.