## Video Guide
<p align="center">
<a href="https://www.youtube.com/channel/UC6XtKN03AnWbN60ZJ-tQhVw"><img src="https://i.imgur.com/jZ3g5Df.jpg" width="500"></a>
</p>

# Prerequisites
* [Python 3](https://www.python.org/downloads/)
* [git](https://git-scm.com/)
* [Port Foward Port 80](https://portforward.com/guides.htm)

# Windows
0. Install and follow all the setup guides for the Prerequisites
1. Create a new directory
2. Open a terminal in that directory (if you are using windows just type cmd in the file explorer)
> ![ ](https://i.imgur.com/unNoqLu.gif)
3. Type the following commands
```bash
git clone https://github.com/NotReeceHarris/DataStore3.git
```
```bash
cd DataStore3/server
```
```bash
pip install -r requirements.txt --no-warn-script-location
```
```bash
python CreateUser.py
```
```bash
python main.py
```
7. Head over to your dashboard, your URL should appear on the screen if not go to your browser and enter your private IP followed by the port you entered. Example 10.0.0.1:80
# Linux
Enter the following commands
```bash
sudo su
```
```bash
sudo apt-get install git
```
```bash
sudo apt-get install tmux
```
```bash
sudo apt-get install python3
```
```bash
sudo apt-get install python3-pip
```
```bash
git clone https://github.com/NotReeceHarris/DataStore3.git
```
```bash
cd DataStore3/server
```
```bash
pip install -r requirements.txt --no-warn-script-location
```
```bash
clear
```
```bash
python CreateUser.py
```
```bash
tmux
```
```bash
python main.py
```
7. Head over to your dashboard, your URL should appear on the screen if not go to your browser and enter your private IP followed by the port you entered. Example 10.0.0.1:80
