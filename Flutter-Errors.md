Welcome to the Flutter Guide to Errors!

I develop Flutter projects on my own. During this time, I realized that errors can occur even when everything seems to be fine. For every error, I was googling, but sometimes we (me and other developers 😄) can use the same sentences for different errors. I'm sure you understand me 🤫. Therefore, I decided to prepare this guide for myself and for you.

Okay, let's start 🚀!

# Flutter Errors
### **To find errors**
Sometimes there can be errors, but we cannot see any log in the debug console. So, we can use Dart: Capture Logs feature to see them.

![image](https://github.com/denizguvel/notebooks/assets/38165076/a99d280b-c7e2-40db-9d5b-a867f1f32532)

_For example:_
Today, I created a new Flutter project with a Firebase connection. I started the emulator for debugging. The debug session started but suddenly stopped without any errors. I tried many solutions, especially from this link: https://stackoverflow.com/questions/76003369/flutter-project-does-not-work-on-debug-mode
None of them worked because I couldn't find the reason for the problem. A few hours later, I learned about the Dart: Capture Logs feature, and then I found the reason.

![image](https://github.com/denizguvel/notebooks/assets/38165076/880590f3-6d13-4874-9c2a-1916ec0cd1cf)

You can find more details from there: https://dartcode.org/docs/logging/#capture-logs-command

So, that's all.
