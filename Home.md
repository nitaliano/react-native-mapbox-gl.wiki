### Troubleshooting

**I have a custom startup shell and packaging doesn't work**

If you use `zsh` or some other shell (like I @tmcw do), you will need to either change Terminal to use the default shell (aka, 'give in') or you can inform React Native of your alternative shell choice and change the shell location in the build scripts:

![](https://dl.dropboxusercontent.com/s/ld9r2qasinwk3kd/2016-03-14%20at%2012.10%20PM.png)

Set your shell location in **Bundle React Native code and images** in the **Build Phases** tab of your application **Target**.