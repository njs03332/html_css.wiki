# Using C9 and GitHub Pages
> Let's start coding with C9 and build our own website using GitHub pages!
## Github Pages
Using GitHub Pages, we can host public web pages on GitHub's servers via Git repositories.  
This is a very easy (and **free**) way to host static web pages!

### Before getting started
Let's change our index.html file like below just to make it look nicer.  
You can put your own name in the `<title>` element instead of mine!
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
      <title>Yuri's Page!</title>
  </head>
  <body>
    <h1>This is my first page.</h1>
    <p>I am very proud of it.</p>
  </body>
</html>
```
Now we are ready.
### Let's get started!
1. Go to [GitHub](https://github.com)
2. Create a GitHub account (keep the free plan)
3. Create a New User Pages Repository  
  _The Repository name should be **\<username\>.github.io**_    
  ![creating a repository](img/github-account.png)
4. Go to [C9](https://c9.io/login) and click the GitHub icon
5. Authorization
6. Enter your GitHub account email and password and sign in
7. Go to 'Repositories' and clone your repo    
  ![c9-clone repo](img/c9-clone_repo.png)
8. Create a Workspace from repo    
  ![c9-create workspace](img/c9-create_workspace.png)
9. Upload your `index.html` file    
  ![c9-upload file](img/c9-upload_file.png)
10. Some useful shortcuts for editing
    * Ctrl + s = save current file
    * Ctrl + z = undo previous action
    * Ctrl + Shift + z = redo the action
    * [and more](https://docs.c9.io/docs/keybindings)
11. You can use 'Preview' to check your changes in real time    
  ![c9-preview.png](img/c9-preview.png)
12. You can preview on your browser as well
  ![c9-preview on browser](img/c9-preview_browser.png)    
> You will have to reference the following 13~16 steps every time you want to reflect your changes to your GitHub repo.
13. Type `git status` on your bash to check untracked files  
  _Do not worry if you don't understand some ideas related to git! For now, let's just follow these instructions to host the pages we have made._
  ![c9-bash git status](img/c9-bash-status.png)
14. Type `git add index.html` on your bash to add your file  
  _Alternatively, you can type `git add .` to add all files that have changed! (which is, in our case, only the `index.html` file)_
15. Type `git commit -m "initial commit"` to commit your changes
16. Type `git push origin master` to push your commit to GitHub  
17. Go to your repo on GitHub and view your changes
18. On a new tab on your browser, go to your page by typing in the url `<username>.github.io`  
_You might need to wait 5-10 minutes_
  ![github-page hosted](img/github-page_hosted.png)