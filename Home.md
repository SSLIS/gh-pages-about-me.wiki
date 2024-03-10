Welcome to the gh-pages-about-me wiki! If you want to learn more about how you can use GitHub Pages to publish a simple static website, you've come to the right place! The steps outlined below will help you to create a GitHub repository that hosts a small 'about me' web page, that is made publicly accessible thanks to the [GitHub Pages](https://pages.github.com) service.

For more information, you can check out my video lecture on [Publishing Web Content with GitHub Pages](https://play.hb.se/media/0_5agfo9py). While that video was recorded before I designed this repository, and therefore does not reference it yet, the lecture follows a very similar procedure and should answer most of your questions.

These instructions do not require any previous knowledge about `git` or GitHub, but do assume that you have an active GitHub Account, and that you have downloaded the [GitHub Desktop](https://desktop.github.com/) software. A very basic knowledge of `HTML` and `CSS` is also useful.

For a low-threshold introduction to git and GitHub, including a quick introduction to this repository, a live run-through of some of the commands of your basic git and GitHub workflows, and definitions of concepts like fork, commit, push, and pull request be sure to check out [my pizzaParty repository](https://github.com/SSLIS/pizzaParty), and [its accompanying video lecture](https://play.hb.se/media/0_mvgov641).

# Use this template repository

On the top right of this page (or any page belonging to this repository), you will find a green button that says `Use this template`.

1. Click on the button
2. Choose `Create a new repository`
3. Choose a name for your repository (e.g.: `about-me`)
4. Make sure the visibility of your new repository is set to `Public`
5. Click on the green button saying `Create repository`

Once you have completed step `5.`, you will be directed to the home page of your own repository. Creating your repository will automatically trigger a process that cleans up your repository, removing files that are not relevant to your personal clone of the template repository (such as our [license](https://github.com/SSLIS/gh-pages-about-me/blob/main/LICENSE) or [code of conduct](https://github.com/SSLIS/gh-pages-about-me/blob/main/CODE_OF_CONDUCT.md)). This process takes a bit of time (usually less than a minute), and results in your repository's first new version (or: `commit`). 

We recommend that you wait to go to the next step until this process is finished. Just refresh the home page of your repository a few times, until you notice the change (fewer files in your repository, and some dummy text in your README file). If you are unsure whether this process is finished or not, go to the `Actions` tab, where you should find one workflow listed, called `first time setup of repo`. If this workflow is preceded by an orange dot, the process is still running. When it is finished, this dot will become a grey circle with a slash in the middle, as shown here: 

<img width="1261" alt="Screenshot 2024-03-10 at 16 50 56" src="https://github.com/SSLIS/gh-pages-about-me/assets/7235631/d24f5122-4571-4fad-ad25-cf81c2bd5a01">

**Note**: Step `4.` is crucial, because at the moment GitHub does not allow you to publish a website (using GitHub Pages) based on a private repository (at least: without a GitHub Pro subscription). Thankfully, it's quite easy to turn a private repository into a public one, and vice versa. If the repository you'd like to publish your website from is currently set to 'private', just go to your repository's GitHub page, navigate to `Settings`, scroll all the way down to the `Danger Zone` section, click on `Change visibility`, and follow GitHub's security prompts. 

# Download the template onto your computer

1. Open GitHub Desktop
2. Click on `Add` > `Clone repository...`
3. Select the repository you've just created
4. Select a place where to save your clone of the repository

# Make it your own
Now, you can start making changes to your own copy of the repository. Strictly speaking, this step is completely optional. It just allows you to customise your web page.

## Modify the web pages

1. Find the repository on your computer (this is where you saved it in `4.` above)
2. Open the `index.html` file in a text editor, and start making changes, for example by filling out the information in the template, or by writing some completely new `html`.
3. Save your changes (in order for them to take effect)
4. Open the `index.html` file in your preferred browser, to check out your changes.
5. If you would like to also change the layout of the page (e.g. background color, etc.), modify the `style.css` file (inside the `css` subdirectory) to your heart's content.
6. Here too, you can check out how your website is progressing by refreshing the page in your browser.
7. When you're done, be sure that all the changes you've made in the files you've edited (e.g. `index.html` and `style.html`) are saved.

**Note**: As soon as you finish the next step (below), the information you've added to your website (e.g. in `index.html`) will be made public -- first in the online GitHub repository, and afterwards also in the form of a publicly available website. Therefore, it is important that you **do not add any information that you are not comfortable sharing** (e.g. personal information). Of course, it is always possible to deactivate your website, and/or to delete your repository -- in case you are unhappy with the results, or it contains information you are no longer comfortable sharing. For some instructions on how to do that, scroll down to the bottom of this wiki page.

## Commit your changes

Once you are happy with (some of) the changes you've made to your website, you can `commit` your changes to save a new version of your repository.

1. Go back to GitHub Desktop
2. Have a look at what is in the `Changes` tab
3. If there are any changes you're not ready to `commit` to yet, uncheck their check marks
4. Write a commit message (e.g. `updated my information`) 
5. Click on the blue `Commit to main` button at the bottom

## Push your content to your GitHub account

1. Still in GitHub Desktop, click on the button to push your changes to the remote repository (top right)
2. Visit your online account on the GitHub website
3. Find your repository
4. Admire your changes

# Deploy your website with GitHub Pages

1. Still on your repository's pages on your GitHub account, navigate to the `Settings` tab
2. In the menu on the left, click on the `Pages` tab
3. Under `Source`, make sure the option `Deploy from a branch` is selected
4. Under `Branch`, select `main`, then `\(root)`, and hit `Save`
5. A blue banner on the top will now read: `GitHub Pages source saved`

# Check out your website

After finishing the previous step, GitHub Pages starts to deploy your website on its servers, which takes some time. For a simple website like the one in this template, you will not have to wait long (maybe a minute or two). But as the website grows, takes up more space, and becomes more complex, waiting times will increase as well. 

If you navigate back to your repository's 'home page', you may notice an orange dot at the top of your repository, next to your username and latest commit message, as shown here: 

<img width="918" alt="Screenshot 2024-03-10 at 11 45 07" src="https://github.com/SSLIS/gh-pages-about-me/assets/7235631/6fd3707c-b3e2-4530-8f6f-7b7ec932ebf9">

This dot signifies that GitHub Pages is still busy deploying. You can click on the dot to check out where exactly GitHub Pages is in this process. **Refresh your page now and then while you are waiting**, otherwise you may fail to notice that the process has finished. 

Once GitHub Pages is ready, and your website is published, the orange dot will change into a green checkmark, as shown here: 

<img width="924" alt="Screenshot 2024-03-10 at 11 51 27" src="https://github.com/SSLIS/gh-pages-about-me/assets/7235631/0ed85ed7-4477-4b8d-b5ef-cdcbf38c9144">

(**Note**: If the orange dot turns into a red `x` instead, something has gone wrong and GitHub Pages has failed to deploy your website). 

To view the fruit of your labor, navigate back to `Settings` > `Pages`. At the top of that page, you should now see a message that `your site is live`, with a link, and a button to `Visit site`. Click on the button or link to visit your website.

# Continue developing your website

The way GitHub Pages works, is that any time your (online) GitHub (cloud) repository registers one or more new commits, it will automatically redeploy your website and apply those changes. So, if you:

1. Make changes on the local version of your repository, stored on your computer
2. Always save your changes!
3. Check the changes you've made locally, by opening your website (e.g. the `index.html` file) in a browser
4. When satisfied, `commit` to those changes (e.g. using GitHub Desktop, as described above)
5. When you're ready, `push` those changes to your GitHub account (e.g. using GitHub Desktop, as described above)

Your GitHub account will again show an orange dot until the website is finished deploying. Once that dot has turned into a green check mark, when you visit your website (and **refresh your page**, to clear the cache), you should be able to see the changes you've made to your public website.

Of course, as noted above, this deployment takes some time, and waiting times will increase as your website grows. Therefore, if you are redeploying and checking out every single change you've made to your website on the public version, you will waste a lot of time. A better workflow would be to do your work locally, on the repository you've saved on your computer. When you save your files, you will notice any changes you've made immediately, in your browser. Then, when you've finished working on a specific issue, you can bundle together all your `commit`s, and push them all to the GitHub repository, where they will be deployed and take effect on your public website.


# On disabling your website, or deleting your repository

If, after completing this exercise, you no longer wish to host this particular website, there are many options for getting -- each a bit more comprehensive and permanent than the rest. You can a) disable GitHub Pages; b) make your repository private; or c) delete your repository.

## Disabling GitHub Pages

If all you want to do is to stop GitHub from publishing your website, you can disable GitHub Pages. You can do this by:

1. Navigating back to `Settings` > `Pages`
2. Under `Branch` change `main` into `none`
3. Hit `Save`

Done! Your website is now no longer accessible online.

## Making your repository private

Since GitHub Pages only works on public repositories, you can also change the visibility of your repository to get rid of your website. This way, no one else but you will be able to see your repository, and your website will stop working at the same time. This could be a good idea if you want to keep the option of opening up our repository and website again in the future. You can do this by:

1. Navigating to `Settings`
2. Scrolling down to the `Danger Zone`
3. Clicking on `Change visibility`
4. Following GitHub's security prompts

Done! Your website is now no longer accessible online, and your repository is only visible to you.

## Deleting your repository

If you have no intention of ever reactivating your repository or website, and see no other uses or keeping the repository, you can just delete the whole thing. **Careful: This action cannot be undone!**

You can do this by:

1. Navigating to `Settings`
2. Scrolling down to the `Danger Zone`
3. Clicking on `Delete this repository`
4. Following GitHub's security prompts

Done! Your repository has now been deleted from your account, making it inaccessible to anyone (including yourself), while deleting your website in one fell swoop.