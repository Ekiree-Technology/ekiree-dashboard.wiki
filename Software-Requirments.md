Operating System
Mac OS
Ubuntu 22.04.1 or newer
Nixos 24.05 or newer
Windows 10 or newer, with WSL installed (good luck)

Development Tools
Nix Package Manger:
 
Windows Sub System for Linux: for Linux emulation of Windows (Only for windows users)
 https://mnguyen.io/blog/running-nixos-in-production/
Git: for version control
https://github.com/git-guides/install-git
SOPS: for secret managment

Database Reader: https://tableplus.com/
A copy of [Build a Website with Django 3](https://www.amazon.com/Build-Website-Django-Nigel-George/dp/0648884406/ref=sr_1_4?crid=1026HPFAJ1HM5&dib=eyJ2IjoiMSJ9.UobmEIfkIsVx3fJ7jA3OiIRcI6NCnsufAbvov6CoLpdzRwwK25nuFHCEI1FjFqyEpBbcZnTk93PQn8yvnaCDPeAAWTJyW9idmKxIIFSxmJU.NMNxb2pZCRLZYkdIQUswxHxPedyaldfcmrDu4VvSoTI&dib_tag=se&keywords=Build+a+Website+With+Django+4&qid=1710627840&s=books&sprefix=build+a+website+with+django+4%2Cstripbooks%2C138&sr=1-4)
VS Code: an integrated development environment 
https://code.visualstudio.com/
Mac Users will need to configure vs code to work with their terminal
In your terminal run the following  command
sudo xattr -r -d com.apple.quarantine "/Applications/Visual Studio [Code.app](http://code.app/)"
Then you can open visual studio code follow these steps

Python
Pyright : python lsp
mypy: python static typing
ruff: python formatting and linting
isort: python formatting

Optional
Neovim: https://neovim.io/
Install the unstable/overnight version
You can install the neovim package  in vs code to get a fully featured vim env
Nix package manager: https://nixos.org/download/ 
 A package manager that allows us to decoratively configure our development environments
Watch this video about basic Linux commands: