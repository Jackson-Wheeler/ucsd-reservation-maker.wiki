Instructions for how to run the UCSD-Reservation-Maker program.

Three steps:
1. [env file](#env-file)
2. [config.yaml file](#configyaml-file)
3. [make-reservation](#run-make-reservation)

# `env` file
**Summary:** add your OneStop login information to the `env` file

In order for the program to make a reservation for you, it needs to sign in to your OneStop account on an automated browser. By entering your username and password into the `env` file, the program is able to accomplish this.

Example:
```
USERNAME="example@ucsd.edu"
PASSWORD="password1234"
```

# `config.yaml` file

# `make-reservation`