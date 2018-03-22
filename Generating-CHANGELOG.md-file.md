# Generating the CHANGELOG.md file

The ``CHANGELOG.md`` file is constructed using the automated build tool available [here](https://github.com/skywinder/github-changelog-generator)

You will need to install this tool first. 

    $ [sudo] gem install github_changelog_generator

As the script will require more the 50 github requests you are required to authenticate to GitHub using a token. The way to generate the token is described [here](https://github.com/skywinder/github-changelog-generator#github-token). This can be added to your ``.bashrc`` or equivalent file. 
   
    export CHANGELOG_GITHUB_TOKEN=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX

Then the file is build using:

    github_changelog_generator QuantEcon/QuantEcon.py

Run this at the base level of QuantEcon.py repository or transfer the resulting ``CHANGELOG.md``