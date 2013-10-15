# Answer to all your questions!


# I was able to get wiki page offline, but I am not able to commit wiki page

This is due to an issue with the wildcard which does not allow the SSL certificate to work for subdomain. You can use the following work around:

- first set the environment variable GIT_SSL_NO_VERIFY to 1 by typing the following command in a terminal:
  export GIT_SSL_NO_VERIFY=1
- then change the .git/config file to precise you want to use https (http is read only)
- then push your modifications using the following command in a terminal:
  git push
- you will be prompt for username and password. Your username is the name of your gmail address (without @gmail.com), and the password can be found by going at page https://code.google.com/hosting/settings