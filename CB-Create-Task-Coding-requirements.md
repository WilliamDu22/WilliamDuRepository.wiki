{% include Navbar.html %}
# Create Task Project #
## Project Description: ##
**Sports Roster** I will be added a sports roster page where if you type in a NBA team the list of players will come up.
* #### Program Purpose: Create an application that helps people see the current player for the sport team.
* #### Input: The user will input a name of the NBA team
* #### Lists: There will be a dictionary which is a list in a list. The first list is team then the second is the player. 
* #### Procedure: first they will type a team then if nothing is in the list it will show an error but if not it will show the list.
* #### Parameters: The inputs of users will be displayed on the main page of the search bar.
* #### Iteration: Users are able quicky see the list of players
* #### Output: The output will be the list of players
* #### Sequencing: Sequencing will be the list of code in order of what shows up
## Two Program Code Snippets: ##
Code Snippet #1:
```


    var dict={

        "76ers":["Charles Bassey"," Charlie Brown Jr"," Joel Embiid"," Danny Green"," James Harden"," Tobias Harris"," Isaiah Joe"," DeAndre Jordan"," Furkan Korkmaz"," Tyrese Maxey"," Paul Millsap"," Shake Milton"," Georges Niang"," Myles Powell"," Paul Reed"," Jaden Springer"," and Matisse Thybulle"],
        "bucks":["Allen, Grayson","Antetokounmpo, Thanasis","Antetokounmpo, Giannis","Bembry, DeAndre","Carter, Jevon","Connaughton, Pat","Holiday, Jrue","Hill, George","Ibaka, Serge","Lopez, Brook","Middleton, Khris","Matthews, Wesley","Mamukelashvili, Sandro","Nwora, Jordan","Portis, Bobby","Wigginton, Lindell"],
        "bulls":["Bradley, Tony","Brown Jr., Troy","Ball, Lonzo","Caruso, Alex","Cook, Tyler","Dosunmu, Ayo","DeRozan, DeMar","Green, Javonte","Hill, Malcolm","Jones Jr., Derrick","LaVine, Zach","Simonovic, Marko","Thompson, Tristan","Thomas, Matt","Vucevic, Nikola","Williams, Patrick","White, Coby"],
        "cavaliers":["Allen, Jarrett","Davis, Ed","Goodwin, Brandon","Garland, Darius","LeVert, Caris","Love, Kevin","Markkanen, Lauri","Mobley, Evan","Nembhard Jr., RJ","Okoro, Isaac","Osman, Cedi","Rondo, Rajon","Stevens, Lamar","Sexton, Collin","Wade, Dean","Windler, Dylan"],
        "celtics":["Brown, Jaylen","Fitts, Malik","Hauser, Sam","Horford, Al","Kornet, Luke","Martin, Kelan","Nesmith, Aaron","Pritchard, Payton","Smart, Marcus","Thomas, Brodric","Theis, Daniel","Tatum, Jayson","Williams, Grant","Williams III, Robert","White, Derrick"],
        "clippers":["Boston Jr., Brandon","Batum, Nicolas","Covington, Robert","Coffey, Amir","George, Paul","Hartenstein, Isaiah","Hood, Rodney","Jackson, Reggie","Kennard, Luke","Leonard, Kawhi","Mann, Terance","Morris Sr., Marcus","Ojeleye, Semi","Powell, Norman","Preston, Jason","Scrubb, Jay","Zubac, Ivica"],
        "grizzlies":["Adams, Steven","Aldama, Santi","Anderson, Kyle","Brooks, Dillon","Bane, Desmond","Culver, Jarrett","Clarke, Brandon","Jones, Tyus","Jackson Jr., Jaren","Konchar, John","Melton, De Anthony","Morant, Ja","Pons, Yves","Tillman, Xavier","Tillie, Killian","Terry, Tyrell","Williams, Ziaire"],
        "hawks":["Bogdanovic, Bogdan","Cooper, Sharife","Capela, Clint","Collins, John","Dieng, Gorgui","Gallinari, Danilo","Huerter, Kevin","Hunter, De Andre","Johnson, Jalen","Knox II, Kevin","Luwawu-Cabarrot, Timothe","Mays, Skylar","Okongwu, Onyeka","Wright, Delon","Williams, Lou","Young, Trae"],
        "heat":["Adebayo, Bam","Butler, Jimmy","Dedmon, Dewayne","Guy, Kyle","Herro, Tyler","Haslem, Udonis","Lowry, Kyle","Martin, Caleb","Morris, Markieff","Oladipo, Victor","Robinson, Duncan","Strus, Max","Smart, Javonte","Tucker, P.J.","Vincent, Gabe","Yurtseven, Omer"],
        "hornets":["Bridges, Miles","Bouknight, James","Ball, LaMelo","Harrell, Montrezl","Hayward, Gordon","Jones, Kai","Kulboka, Arnoldas","Lewis, Scottie","McDaniels, Jalen","Martin, Cody","Oubre Jr., Kelly","Plumlee, Mason","Richards, Nick","Rozier, Terry","Thor, JT","Washington, P.J."],
        "jazz":["Azubuike, Udoka","Alexander-Walker, Nickeil","Butler, Jared","Bogdanovic, Bojan","Conley, Mike","Clarkson, Jordan","Forrest, Trent","Gobert, Rudy","Gay, Rudy","Hernangomez, Juancho","House Jr., Danuel","Mitchell, Donovan","Neale, Royce","Paschall, Eric","Sneed, Xavier","Whiteside, Hassan"],
        "kings":["Barnes, Harrison","DiVincenzo, Donte","Davis, Terence","Fox, Aaron","Holiday, Justin","Holmes, Richaun","Harkless, Maurice","Jones, Damian","Jackson, Josh","Len, Alex","Lamb, Jeremy","Lyles, Trey","Metu, Chimezie","Mitchell, Davion","Queta, Neemias","Sabonis, Domantas"],
        "knicks":["Ryan Arcidiacono ","Alec Burks ", "RJ Barrett ", "Evan Fournier ", "Quentin Grimes ", "Taj Gibson ", "Miles McBride ", "Nerlens Noel ", "Immanuel Quickley ", "Derrick Rose ", "Mitchell Robinson ", "Cam Reddish ", "Julius Randle ", "Jericho Sims ", "Luka Samanic ", "Obi Toppin ","Kemba Walker "],
        "lakers":["Ariza, Trevor","Anthony, Carmelo","Bradley, Avery","Bazemore, Kent","Doumbouya, Sekou","Davis, Anthony","Ellington, Wayne","Howard, Dwight","Horton-Tucker, Talen","Jordan, DeAndre","Jones, Mason","Johnson, Stanley","James, LeBron","Monk, Malik","Nunn, Kendrick","Reaves, Austin","Westbrook, Russell"],
        "magic":["Anthony, Cole","Brazdeikis, Ignas","Bamba, Mo","Bol, Bol","Carter Jr., Wendell","Fultz, Markelle","Harris, Gary","Hampton, R.J.","Isaac, Jonathan","Lopez, Robin","Okeke, Chuma","Ross, Terrence","Suggs, Jalen","Schofield, Admiral","Wagner, Franz","Wagner, Moritz"],
        "nets":["Aldridge, LaMarcus","Brown, Bruce","Curry, Seth","Claxton, Nic","Drummond, Andre","Duke Jr., David","Dragic, Goran","Durant, Kevin","Edwards, Kessler","Griffin, Blake","Harris, Joe","Irving, Kyrie","Johnson, James","Mills, Patty","Sharpe, Ron","Simmons, Ben","Thomas, Cam"],
        "pacers":["Brogdon, Malcolm","Brissett, Oshae","Bitadze, Goga","Duarte, Chris","Haliburton, Tyrese","Hield, Buddy","Jackson, Isaiah","McConnell, T.J.","Rubio, Ricky","Stephenson, Lance","Smith, Jalen","Sykes, Keifer","Taylor, Terry","Turner, Myles","Warren, T.J.","Washington Jr., Duane"],
        "pelicans":["Alvarado, Jose","Clark, Gary","Graham, Devonte","Hernangomez, Willy","Hayes, Jaxson","Ingram, Brandon","Jones, Herbert","Lewis Jr., Kira","McCollum, CJ","Marshall, Naji","Murphy III, Trey","Nance Jr., Larry","Snell, Tony","Temple, Garrett","Valanciunas, Jonas","Williamson, Zion"],
        "rockets":["Christopher, Josh","Fernando, Bruno","Gordon, Eric","Green, Jalen","Garuba, Usman","Mathews, Garrison","Martin Jr., Kenyon","Nwaba, David","Nix, Daishen","Porter Jr., Kevin","Queen, Trevelin","Schroder, Dennis","Sengun, Alperen","Tate, Sean","Wall, John","Wood, Christian"],
        "spurs":["Bates-Diop, Keita","Cacok, Devontae","Collins, Zach","Jones, Tre","Johnson, Keldon","Langford, Romeo","Landale, Jock","McDermott, Doug","Murray, Dejounte","Primo, Joshua","Poeltl, Jakob","Richardson, Josh","Satoransky, Tomas","Vassell, Devin","Walker IV, Lonnie","Wieskamp, Joe"],
        "suns":["Ayton, Deandre","Bridges, Mikal","Booker, Devin","Biyombo, Bismack","Craig, Torrey","Crowder, Jae","Holiday, Aaron","Johnson, Cameron","Kaminsky, Frank","McGee, JaVale","Paul, Chris","Payne, Cameron","Payton, Elfrid","Shamet, Landry","Saric, Dario","Wainright, Ish"],
        "timberwolves":["Beasley, Malik","Bolmaro, Leandro","Beverley, Patrick","Edwards, Anthony","Knight, Nathan","Layman, Jake","McLaughlin, Jordan","McDaniels, Jaden","Nowell, Jaylen","Okogie, Josh","Prince, Taurean","Russell, Angelo","Reid, Naz","Towns, Karl-Anthony","Vanderbilt, Jarred","Wright IV, McKinley"],
        "trail blazers":["Brown III, Greg","Blevins, Keljin","Bledsoe, Eric","Elleby, CJ","Eubanks, Drew","Hart, Josh","Hughes, Elijah","Ingles, Joe","Johnson, Keon","Little, Nassir","Lillard, Damian","Louzada, Didi","McLemore, Ben","Nurkic, Jusuf","Simons, Anfernee","Winslow, Justise","Williams, Brandon","Watford, Trendon"],
        "warriors":["Bjelica, Nemanja","Curry, Stephen","Chiozza, Chris","Green, Draymond","Iguodala, Andre","Kuminga, Jonathan","Lee, Damion","Looney, Kevon","Moody, Moses","Porter Jr., Otto","Poole, Jordan","Payton II, Gary","Toscano-Anderson, Juan","Thompson, Klay","Wiseman, James","Weatherspoon, Quinndary","Wiggins, Andrew"],
        "wizards":["Avdija, Deni","Ayayi, Joel","Bryant, Thomas","Beal, Bradley","Caldwell-Pope, Kentavious","Carey Jr., Vernon","Gill, Anthony","Gafford, Daniel","Hachimura, Rui","Kuzma, Kyle","Kispert, Corey","Neto, Raul","Porzingis, Kristaps","Smith, Ish","Todd, Isaiah","Winston, Cassius"]


    };```
Code Snippet #2:
<style>
    body {background-color: #63cbee;}
    searchbar {
        border: 2px
    }
</style>


    <style>
        body {
            font-family: Arial;
            margin: 0;
        }

        .header {
            padding: 60px;
            text-align: center;
            background: #ffb133;
            color: white;
            font-size: 30px;
        }

        /* Page Content */
        .content {padding:20px;}
    </style>
</head>
<body>
```
## The Create Task Project Written Responses: ##