## Logical View

### These are the functionalities provided to the user. 

Including but not limited to:

* Playing and Pausing a Song

* Browsing Playlists

* Browsing Genres

* Increasing and Decreasing the Volume

![StateDiagram](https://user-images.githubusercontent.com/77278297/191821076-af2d088d-51dc-4d9a-a500-1d4eee1180b5.jpg)


## Development View

### The software administration from the point of view of the programmer.


## Process View

###  The dynamic aspects of the system, explaining the system processes and how they communicate.

* A user will type in user credentials and they will be sent to the API. If incorrect details are entered, the system wil request user credetials again. The system will be in a loop until valid credentials are entered.
* Once valid credentials are entered, users can browse the homepage, or search songs. A request will be sent to the API with the query. API will send back a response with the requested data.
* Once the response is received, it displays the song list. A user may press the song name and a request is sent to the API with the song ID and the song plays.


![SequenceDiagram](https://user-images.githubusercontent.com/77278297/191838951-419d5fa0-3937-42e7-8f3a-0e678114bdba.jpg)

## Physical View

### The physical distribution of the system, as well as the physical connections between distributed parts.

* Device nodes include:
    - Client device which can either be a mobile cellphone or a computer.
    - Server device

* Execution Environments include:
    - Web browser running on client device
    - Spotify server


![DeploymentDiagramm](https://user-images.githubusercontent.com/77278297/191844540-ddd4b4f0-114b-466c-aa96-f1bcf7e3211c.jpg)

## Scenarios

### List of steps defining interactions between a role and a system to achieve some goal.

* Users login

* Spotify API provides authentication feature.

* Spotify API provides song metadata.

* Users browse various playlists.

* Users play songs.

* Users adjust the volume.

![UseCaseDiagram](https://user-images.githubusercontent.com/77278297/191828829-fa16d1e0-d09c-4057-af17-bc7459767cb3.jpg)
![6](https://user-images.githubusercontent.com/69673967/195404916-1dfdd7dd-5e47-464c-8162-cc030cf4361a.jpeg)


