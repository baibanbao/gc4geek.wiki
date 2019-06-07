今天实现了全站迁移，但过程并不顺利，折腾了整整一天，超过12小时。

首先，官方教程不能全信，否则会把人折腾死，看似快的是，其实慢得很。

相反，理解了其原理之后，看似慢的方法，实则很快，这就是搬倒树抓老聒。

[Host on GitHub | Hugo](https://gohugo.io/hosting-and-deployment/hosting-on-github)

官方的办法需要变通。

Step-by-step Instructions 

1. Create a `<YOUR-PROJECT> `(e.g. blog) repository on GitHub. This repository will contain Hugo’s content and other source files.
2. Create a `<USERNAME>.github.io` GitHub repository. This is the repository that will contain the fully rendered version of your Hugo website.
3. `git clone <YOUR-PROJECT-URL> && cd <YOUR-PROJECT>`
4. Make your website work locally (`hugo server` or `hugo server -t <YOURTHEME>`) and open your browser to `http://localhost:1313`
Once you are happy with the results:
5. Press `Ctrl+C` to kill the server
`rm -rf` public to completely remove the public directory
6. `hugo`一下，生成`public`文件夹。

以上都没问题，但是接下来的巧办法，反而害人。

## 最终，还是用我的笨办法才能成功。

1. `git clone <USERNAME>.github.io` 到本地。
2. 把`<YOUR-PROJECT>/public`文件夹里的全部文件，拷贝到`<USERNAME>.github.io`根目录下。
3. 进行 `git add .  && git commit && git push`
