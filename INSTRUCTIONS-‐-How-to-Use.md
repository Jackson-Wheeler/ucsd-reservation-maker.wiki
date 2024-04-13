Instructions for how to configure and run the UCSD Reservation Maker program.

Three steps:
1. [env file](#env-file)
2. [config.yaml file](#configyaml-file)
3. [make-reservation](#make-reservation)

# `env` file
**Summary:** add your OneStop login information to the `env` file

In order for the program to make a reservation for you, it needs to sign in to your OneStop account on an automated browser. By entering your username and password into the `env` file, the program is able to accomplish this.

### Example `env` file:
--------------
```sh
USERNAME="example@ucsd.edu"
PASSWORD="password1234"
```
--------------

Note that for this program to work, you need to have a OneStop account specific to the reservation page. The script is not made to sign in through UCSD SSO. So you will need to create a specific password for Reservation website login for this program to be able to sign in & make reservations for you.

# `config.yaml` file
**Summary:** `config.yaml` is where you tell the program what reservations to make and the details of those reservations.

Fill in the reservation details, the room preference order, and the reservation times you desire in `config.yaml`. The program will make a reservation for each date/time listed, choosing the first available room (in the order of your listed room preference order), with the reservation details you specify.

Note that some settings have example values given and some do not. Be sure to correctly modify the example values and add any missing values before running the program. 

(Note that lines beginning with '#' are comments. Changing them will have no affect to the program)

### Example `config.yaml` file:
--------------
```yaml
# -----------------------------------------
# Configuration file for defining reservations
# -----------------------------------------

# ...

# -- Reservation Details --
reservation_details:
  # Number of People 
  # notes: for PC study room minimum is 1 and max is 4
  num_people: 4
  
  # Event Name
  event_name: Jesus Lovers :)

  # 1st Contact Name
  contact_name: John Smith

  # 1st Contact Phone Number 
  contact_phone: 123-456-7890

  # 1st Contact Email
  contact_email: john@ucsd.edu

  # Description of Event
  description: Group Study
# --- End of Reservation Details ---


# -- Room Preference Order --
# List the rooms you desire in order of preference. The program will
# book the first available one.
#
# notes: 
# - write full name of room exactly as it appears on the reservation page
# (e.g. "Price Center Study Room 0", "Port of Long Beach | Coworking Corner")
# - only PC study rooms & the Port of Long Beach room are currently supported 
room_preference_order:
  - Price Center Study Room 0
  - Price Center Study Room 4
  - Price Center Study Room 5
  - Price Center Study Room 6
  - Price Center Study Room 7
# --- End of Room Preference Order ---


# -- Reservation Dates & Times --
# List the dates and times you would like to reserve the room for. 
# Multiple dates and times are allowed.
#
# notes:
# - UCSD policy maximum of 4 hours of reservation on any given day &
# only 1 reservation per day
reservation_times:
  - date: 2/9/2024
    startTime: 11am
    endTime: 3pm
  - date: 2/10/2024
    startTime: 11am
    endTime: 3pm
  - date: 2/11/2024
    startTime: 11am
    endTime: 3pm
# --- End of Reservation Dates & Times ---
```
--------------
**Result of example file:** The above configuration file will result in the program making three reservations (on the days and times listed), attempting to reserve rooms in order of the room preference order list (highest preference at top), and using the values in the reservation details section to fill in the reservation details for each booking.



# `make-reservation`
It's time to run our program!

**Summary**: run `make-reservation` from the terminal/console and it will get to work!

Disclaimer: if you haven't worked with the terminal/console on your computer before, this part may be a little tricky at first.

**Overall Process:**
1. Open the terminal/console application
2. Navigate to the folder for this project (see below for explanation)
3. Run the program (see below)

## 1. Open the terminal/console application
**MacOS:** Cmd+Space -> opens spotlight search. Type "Terminal" and enter

**Windows:** Open the Command Prompt application

## 2. Navigate to the folder for this project
Most likely when you open the terminal/console you will be located at your home directory. You can then use the `cd` command to navigate to the directory (folder) where the downloaded UCSD-Reservation-Maker program is. Navigate into the program's folder.

Call me if you need help! :)

## 3. Run the program
### Run Options
There are two modes that you can run the program in.

Modes:
- `-o` (open): open reservations page (logs in and opens the 'Reserve Space' view at the date and time of the first reservation in the config file). Does not make any reservations. Purpose: for viewing what dates and times are available.
- `-r` (run): make reservations according to the configuration file (`config.yaml`). It logs in, creates reservations at the times and with the room preference order provided in that configuration file.

### ***MacOS*** or ***Linux***
For opening the room reservation page without yet making a reservation, run the following command:
```sh
./make-reservation -o
```

For the actual room reservation functionality, run the following command:
```sh
./make-reservation -r
```

### ***Windows***
For opening the room reservation page without yet making a reservation, run the following command:
```sh
make-reservation.exe -o
```

For the actual room reservation functionality, run the following command:
```sh
make-reservation.exe -r
```