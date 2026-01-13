Slimy Skirmish is one of the first games I created as a fun way to learn more about java. I worked on it for a month when I was 16 and it came out pretty well. It is unfinished however it may be continued and polished at some point in the future.

HOW TO RUN (Windows):

Requirements
- Java (JDK 8+)
- Git (optional, but recommended)

Download
- Clone the repository and navigate to directory
1. git clone https://github.com/RickyProjects/Slimy_Skirmish.git
2. cd Slimy_Skirmish

- Copy the following commands into command prompt to run
1. rmdir /s /q out 2>nul
2. mkdir out
3. dir /s /b *.java > sources.txt
4. javac -d out @sources.txt
5. java -cp "out;." main.Main
