# Native vs. Web
As the tool is not terminal-based, but is operated through a GUI, during the designing phase, there was the above, crucial dilemma about its running environment.

On one hand, concerning the pros of the online/web approach, the application would be available to everyone with internet access, without the need for download and installation, it would be platform-independent, it would operate on a server and thus it would not use the user's computational power and resources and it would be easier to develop, maintain and update.

However, the application would require a good internet connection from the users' part, in order to upload the texts to be processed, that could be many hundreds MB, a powerful server from the developers' part (which we, unfortunately, do not own -_-).

On the other hand, concerning the native approach, the pros and cons are the inverses; namely, the application would be available locally forever after an initial download and installation and it would be easy to quickly read big chunks of text data, but its performance would be dependent on running machine's power and it would harder to fix issues and bugs.

Finally, after taking into consideration the above pros and cons and the fact that the target group is accustomed to using desktop programs, it was decided to make the app run locally.

# A Hybrid Approach
However, in order to be able to easily migrate to the web in the future, a hybrid approach was used, by developing the application with [electron](https://github.com/electron/electron), which means that the used technologies (HTML, ReactJS, CSS) are completely web-oriented.