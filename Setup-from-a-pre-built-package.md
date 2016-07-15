## Requirements for Windows
* .Net Framework 4.6
* [S4League Client](https://mega.nz/#!TEVG1SQL!8w3prQrfvvGURaKBVsbroA0nqXazlyBc7JePWmLYfIY)
* Pre-built package can be downloaded from [Releases](https://github.com/wtfblub/NetspherePirates/releases) (Choose binaries_debug.zip)


## Setup the client
First unpack the client to a location of your choice. Then create a new file called `start.bat` and open it with a text editor of your choice and insert the following content:
`start S4Client.exe -rc:eu -lac:eng -auth_server_ip:127.0.0.1`

Now you can start the client by double clicking the `start.bat` file.

## Setup the server
Unpack the pre-built package to a location of your choice and navigate to `tools\extractor`. Copy the content of the folder in your S4League client folder and start `DataExtractor.exe`

After the extractor finishes there should be a folder named `data` move this folder to the `game` folder in your pre-built package folder. Now start `Auth.exe`(**as administrator**) inside the `auth` folder and `Game.exe` inside the `game` folder.

The server creates accounts as you login(password is ignored) by default.