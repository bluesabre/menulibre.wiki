# Contributing to MenuLibre

Welcome! Thinking about contributing to the development of MenuLibre? There's several ways you can help. Pick the one(s) right for you.

## Bug Reporting and Triage

The secret to a high quality project? High quality bug reports that make it easier to identify and resolve bugs. Check out the [Issues page](https://github.com/bluesabre/menulibre/issues) to find or submit new issues and help MenuLibre get fixed faster.

## Code

Have a fix or new feature in development? Send me a [pull request](https://help.github.com/en/articles/about-pull-requests)! I'll review and merge or provide feedback to get everything in order. Let's make MenuLibre a better tool for everybody.

## Documentation

Notice a typo? [Submit an issue](https://github.com/bluesabre/menulibre/issues/new) and let me know about it! Want to expand the documentation further. Fork the wiki (instructions below), make your changes, and submit an issue with a link to your branch so I can review and merge.

### Forking the Wiki and Submitting Your Changes

_Adapted from [Stack Overflow](https://stackoverflow.com/a/11481887)_

1. Manually create a fork of the MenuLibre wiki on your GitHub account:
   - [Create a new repository](https://github.com/new) on your GitHub account, called "MenuLibre-Wiki".
   - Clone the MenuLibre Wiki repository to your local machine: 

     `git clone git@github.com:bluesabre/menulibre.wiki.git`

   - Remove the original "origin" remote and add your github repository as new "origin":

     `git remote rm origin`

     `git remote add origin git@github.com:<YOUR_USERNAME>/MenuLibre-Wiki.git`


1. Make your proposed changes locally, then push them to your GitHub account: 

     `git push -u origin master`

1. [Submit an issue](https://github.com/bluesabre/menulibre/issues/new) to the MenuLibre issue tracker so I can review your changes and merge them in. Please be sure to include a link to your repository and describe what you've changed.

## Translations

MenuLibre translations are managed on [Transifex](https://www.transifex.com/bluesabreorg/menulibre). To contribute, you can submit your translations to Transifex (preferred) or by submitting a pull request on GitHub.

_Adapted from [GeoNode's Documentation (CC-SA)](http://docs.geonode.org/en/master/organizational/contribute/contribute_to_translation.html)_

### Editing Translations Using Transifex

The first workflow for contributing to MenuLibre's translations is by using Transifex. The following steps will demonstrate how to update the translations directly on the Transifex website.

1. Create your account.
   - Go to https://www.transifex.com and click _Try it for free_ and enter the needed information to create your free account.
1. Join the MenuLibre project.
   - After activating the link you’ve got in your email, you will be asked whether you want to start a new project or to join an existing project.
   - Click _join an existing project_ and type _menulibre_ into the search bar. Select the MenuLibre project from the Bluesabre.org organization. You will be directed to the MenuLibre project site on Transifex. 
   - To join the team, click on the _Join team_ button, then click on the language you want to add a translation in.
1. Wait for permission to update translations from the translation leader. You will receive an email or automatically have the ability to submit translations.
1. Start a translation.
   - Click on the _Translate_ button, then select the language where you want to add a translation.
   - Click _untranslated_ and add your translations.
   - When finished, be sure to click the green _save_ button at the top right of the screen!
1. See your translations in the next release of MenuLibre!

### Editing Translations Using GitHub

The second workflow for contributing to MenuLibre's translations is by translating the files on your local machine and send the translation to the MenuLibre official repository in GitHub with pull requests.

Using this option it is assumed that you have a local MenuLibre GitHub repository forked.

1. Update (or create from menulibre.pot) your language template in the po/ directory.

2. After you've made your changes, push them to your remote repository using:

   `$ git commit`

   `$ git push`

3. Now make a pull request and I will push your changes to Transifex to be included in the official repository.