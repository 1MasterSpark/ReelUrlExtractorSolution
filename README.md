**Note: This project was only created for a uni assignment. Feel free to reject the pull request, as I think it's pretty stupid for my uni to make us waste volunteers' time like this**

# Description
This app exists to solve a problem I had a few days ago: Instagram has no way to see what reels you have viewed before, unlike similar social media sites such as YouTube. They do keep track of which comments you have liked, but to see those, you have to actually request it from them, and then they only give you a JSON file with a list of URLs and timestamps. So this app takes that JSON file and returns a text file with a list of URLs and reel descriptions, which is much more useful and could help anyone who, like me, is searching for a reel they have seen before.

# Usage
This is a console app (as making a GUI isn't in the assignment's requirements lol). It takes two parameters: the JSON file with your liked comments history (which you can request from Instagram), and the output filename. Below is an example usage:

```
& 'C:\Program Files\ReelDescriptionExtractor\ReelDescriptionExtractor.exe' liked_comments.json output.txt
```
Simply open a terminal window wherever your liked_comments.json file is and paste the command above, and it should work.
