This is the second page of the wiki, and will deal with the installation of tools for running code analysis.

This page has been written at the "highly technical manager" level, with the assumptions that they

1) "know what Github is"
2) "know what code is"

The assumption is that they additionally have

1) "a copy of Github Desktop"
2) "an updated version of ruby"
3) "know how to open their local Terminal in their MacBook and install / execute command-line software"
4) "an understanding of basic Linux functions / how to navigate folders"

If the previous does not sound like you, maybe you should head to the ["Getting Started"](https://github.com/WriteCodeEveryday/darnbrokenrails/wiki/1-Getting-Started) page

Care will be taken to provide "plain English" documentation, but without using excessive "nerd English". Pictures will only be added for sections that are not showing in the "Getting Started" page.

# Install Bundler-Audit

[bundler-audit](https://github.com/rubysec/bundler-audit) is a ruby gem designed for "Patch-level verification for Bundler."

1) Open the terminal and navigate to the project
2) Run the `gem install bundler-audit` command
![Install Bundler Audit](http://i.imgur.com/Dzqhb7Y.png)

# Install Brakeman

[Brakeman](https://github.com/presidentbeef/brakeman) is an open source static analysis tool which checks Ruby on Rails applications for security vulnerabilities. They have a sexy Pro version that is highly recommended if you do anything relating to Rails that requires high security, but be warned, it costs money.

1) Open the terminal and navigate to the project
2) Run the `gem install brakeman` command
![Install Brakeman](http://i.imgur.com/G12an2H.png)

# Install Rails Best Practices

[Rails Best Practices](https://github.com/flyerhzm/rails_best_practices) is a code metric tool to check the quality of Rails code.

1) Open the terminal and navigate to the project
2) Run the `gem install rails_best_practices` command
![Install Brakeman](http://i.imgur.com/xoTGvbA.png)

Per the installation, you should consider checking out the [rails-bestpractices](https://rails-bestpractices.com/) site before running the tool (there is a lot of stuff there that just couldn't be included that may apply to your company's code, and certain sections in this project just aren't picked up by it.)


