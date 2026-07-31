# Accessing Box storage via rclone

Via our AU accounts, we have unlimited storage on Box for free, which is great.
However, accessing that storage in a programmatic way (e.g., from the command
line on a remote server) for research purposes is not straightforward.
Through various trials and errors, I have found
[Rclone](https://rclone.org/)
to be the best tool for accessing Box cloud storage in a programmatic way.
If you find a better way, please let me know!

Rclone is a command-line tool (written in the language Go)
for managing files stored in the cloud.
It works with a number of cloud storage providers (e.g., Box, Dropbox, Amazon,
Google Drive/Photos/Cloud Storage, Microsoft OneDrive and Azure, etc.), but
here we will focus on how to use it to access your Box storage under your AU
account.

## Installing Rclone on a Linux server

Rclone has
[extensive documentation](https://rclone.org/install/)
for installing it on lots of different platforms.
However, their instructions won't work on a remote Linux server on which you
don't have admin privileges (e.g., the Alabama Super Computer or Easley).
Below are instructions for doing this.

### Downloading and unpacking the precompiled rclone program

First, check your chip architecture:

    uname -m

If you see `x86_64` or `amd64`, use the following command to download a
precompiled rclone program:

    curl -O https://downloads.rclone.org/rclone-current-linux-amd64.zip

If you see `aarch64` or `arm64`, use the following command instead:

    curl -O https://downloads.rclone.org/rclone-current-linux-arm64.zip

Next, unpack the zipped folder that you just downloaded and `cd` into it:

    unzip rclone-current-linux-amd64.zip
    cd rclone-*-linux-amd64

The commands above are verbatim from the Rclone installation instructions, but
now we need to diverge from their instructions a bit.
The rclone instructions tell you to copy the rclone program into the `/usr/bin`
directory, but that requires admin privileges we don't have on most Linux
servers we access.
To get around this, we need to "install" rclone in our home directory.
To do this we need to put the `rclone` program into a folder in our home
directory that is listed in our `PATH` variable.
If you know what that means and already have a "bin" folder in your home
directory, just copy `rclone` there and skip the next section.

### Installing rclone in your home directory

To install command-line programs on a machine on which we don't have admin
privileges, we need to do three things:

1.  Make a directory in our home folder to house executable command-line
    programs (like rclone).
2.  Put rclone in that directory.
3.  Add that directory to our shell's `PATH` variable.

First, create a new "bin" directory in your home directory:

    mkdir ~/bin

Now, copy the `rclone` program into this new folder.
Make sure you are inside the rclone folder you unzipped in the previous
section and then run:

    cp rclone ~/bin

Next, use the following commands to append a line to the hidden dotfile,
`.bashrc` in your home directory:

    echo 'export PATH="${PATH}:${HOME}/bin"' >> ~/.bashrc

Lastly, log out of the server and then back in.
After logging back in, you should be able to use the following command to view
rclone's help menu:

    rclone -h

If this results in the rclone's help info being written to your terminal
screen, you are good to go!

## Configuring rclone to access your AU Box account storage

Next, we need to configure rclone to work well with our AU Box account.
Rclone has
[detailed instructions](https://rclone.org/box/)
for configuring Box.
However, I already went through all of that and settled on a relatively simple
configuration that works well for our purposes.
So, I recommend you simply use the following config.
To do so, first create a directory for your rclone config file and then create
the config file within that directory:

    mkdir -p ~/.config/rclone
    touch ~/.config/rclone.conf

Next, open the `rclone.conf` file with your preferred text editor (I'm showing
an example using nano):

    nano ~/.config/rclone.conf

Then, copy and paste the following content into your `rclone.conf` file:

    [aubox]
    type = box
    
    [aubox_phyletica]
    type = chunker
    remote = aubox:phyletica
    # Box Enterprise Plus has 150GB file size limit
    # Assuming the worst-case scenario that 150 GB limit under Box account settings
    # is in units of 10^9 bytes, but the setting below is in units of 2^30 (or
    # 1024^3) bytes.
    # So, 138 * (2^30 / 10^9) = 148.18 should be safe.
    chunk_size = 138Gi
    
    [aubox_phyletica_data]
    type = chunker
    remote = aubox:phyletica-data-backup
    # Box Enterprise Plus has 150GB file size limit
    # Assuming the worst-case scenario that 150 GB limit under Box account settings
    # is in units of 10^9 bytes, but the setting below is in units of 2^30 (or
    # 1024^3) bytes.
    # So, 138 * (2^30 / 10^9) = 148.18 should be safe.
    chunk_size = 138Gi

The first part simply tells rclone that we want to use the name `aubox` to
refer to our AU Box storage.
The next two sections create names for two folders inside your AU Box storage:
`phyletica` and `phyletica-data-backup`.
I use the names `aubox_phyletica` and `aubox_phyletica_data` for these folders,
respectively.
Note, you are welcome to change these names (the text in the square brackets),
if you want.
If you do, just make sure you use the names you put in your `rclone.conf` file
in all the rclone commands that follow.

The last two sections of the config also tell rclone that we want the two
phyletica folders to have the type "chunker" and use a chunk size of 138GB.
What does this mean?
If you upload a file larger than 138GB (just under Box's file-size limit),
rclone will automatically break up that file into chunks, and if you download
that file in the future, rclone will automatically put the large file back
together for you.
Basically, the "chunked" file behaves like one file from your perspective, but
rclone is doing some magic in the background to make sure you don't exceed file
sizes of 138GB (and thus don't exceed Box's 150G file-size limit).

Note, for best practices for using our lab's two shared Box folders, please
[see this page](Using-the-Phyletica-Box-Folders).

You might notice that there is no information about your AU Box account in the
config file you just created (i.e., no usernames or passwords).
The first time you use rclone to access `aubox`, rclone will give you
instructions for providing that account information.
Let's do that now.

## Providing rclone access to your AU Box

The config file you just created does not tell rclone anything about your AU
Box account.
To provide rclone that info, we just need to try accessing `aubox`, and
rclone will give us instructions.
Try listing the directories in the top-level of your Box storage:

    rclone lsd aubox:

You should get a message like:

    Failed to create file system for "aubox:": failed to configure Box: empty token found - please run "rclone config reconnect aubox:"

Next, run the command rclone suggested:

    rclone config reconnect aubox:

You will see a prompt like:

    Use auto config?
     * Say Y if not sure
     * Say N if you are working on a remote or headless machine
    
    y) Yes (default)
    n) No
    y/n> 

If you are setting up rclone on your local machine that has a web browser
(e.g., your Linux laptop or desktop), type `y` and hit enter.
If you are setting up rclone on a remote Linux server (e.g., the Alabama Super
Computer or the Easley cluster),
type `n` and hit enter.

If you enter `y`, a web browser window should open where you can login to Box
and grant access to rclone.

If you enter `n`, you will get a message like:

    Option config_token.
    For this to work, you will need rclone available on a machine that has
    a web browser available.
    For more help and alternate methods see: https://rclone.org/remote_setup/
    Execute the following on the machine with the web browser (same rclone
    version recommended):
    	rclone authorize "box"
    Then paste the result.
    Enter a value.
    config_token> 

As the message states, now you need to type the command `rclone authorize
"box"` on a machine that has a web browser and then copy the token rclone
provides on that machine and paste it into the prompt on the remote machine.
When you enter this command, a web browser window will open asking you to login
to Box. When you login, you will be redirected to login with your AU account,
after which you will need to complete a 2-factor identification (e.g., a Duo
push). Then, you will see output like the following back on the command line of
your local machine (the one with the web browser):

    <5>NOTICE: If your browser doesn't open automatically go to the following link: http://127.0.0.1:53682/auth?state=BNk1iLIZD_HKD9TQr0nV-Q
    <5>NOTICE: Log in and authorize rclone for access
    <5>NOTICE: Waiting for code...
    <5>NOTICE: Got code
    Paste the following into your remote machine --->
    {"access_token":"<A SECRET TOKEN HERE>","token_type":"bearer","refresh_token":"<A SECRET TOKEN HERE>","expiry":"2026-07-07T15:58:19.957562797-05:00"}
    <---End paste

Copy ALL of the content between the curly braces (including the braces
themselves) and paste it on the prompt on the remote machine.

After pasting the new token, rclone should be able to access Box storage on the
remote machine.

After either route, you should be able to see that a new line has been added to
your `rclone.conf` file. Run the command:

    cat ~/.config/rclone/rclone.conf 

and you should see new `token` line under `[aubox]` that has the keys rclone
can use to access storage in your AU Box account:

    [aubox]
    type = box
    token = {"access_token":"<A SECRET TOKEN HERE>","token_type":"bearer","refresh_token":"<ANOTHER SECRET TOKEN HERE>","expiry":"2026-07-08T18:55:11.433099527-05:00"}

**Dont share the info on the `token` line with anyone** (because then they will
be able to access your Box account).

OK, now you should be able to access your Box storage from the command line
using rclone.
Try listing the directories in the top-level of your Box storage:

    rclone lsd aubox:

and you should see a list of the top-level folders in your AU Box storage.

You can also list the folders in our shared Phyletica Lab Box folder:

    rclone lsd aubox_phyletica:

and you can do the same for our shared data backup folder:

    rclone lsd aubox_phyletica_data:

We'll cover more about how to use rclone below.
Next, we will talk about how to refresh the access tokens Box provided rclone,
because these expire periodically.

## Refreshing Box token

Box grants short-term tokens that rclone uses to access Box storage.
When your token expires you will get an error when you try to use rclone to
access Box that includes something like

    Get "<A VERY LONG URL>": couldn't fetch token: invalid_grant: maybe token expired? - try refreshing with "rclone config reconnect aubox:"

This is telling me that my token is expired for accessing the Box location that
I've named "aubox" in my rclone configuration file
(`~/.config/rclone/rclone.conf`).
To refresh your token, simply enter the command that rclone recommended:

    rclone config reconnect aubox:

rclone will ask you `Already have a token - refresh?`.
If you have used a token on the machine you are working on, type `y` and hit
enter.
If you have never used rclone to access your Box storage on the machine you are
working on type `n` and hit enter.
Next, rclone will ask:

    Use web browser to automatically authenticate rclone with remote?
     * Say Y if the machine running rclone has a web browser you can use
     * Say N if running rclone on a (remote) machine without web browser access
    If not sure try Y. If Y failed, try N.
    
    y) Yes (default)
    n) No
    y/n> 

The rest of the instructions are identical to the
[section above where we established the access tokens for the first time](#providing-rclone-access-to-your-au-box).
Please refer to
[that section](#providing-rclone-access-to-your-au-box)
for how to finish refreshing your Box access tokens.

# How to use rclone to access

Rclone is very well documented, so this is not intended to be exhaustive;
rather, just a brief introduction to the basics.

## Looking around

To list all the files in the `lab-CVs` folder in our shared Phyletica Lab Box
folder:

    rclone ls aubox_phyletica:lab-CVs

Because the `aubox_phyletica` folder is inside the broader `aubox` location,
you can get the same result by doing:

    rclone ls aubox:phyletica/lab-CVs

You might notice that the rclone's `ls` command is recursive by default (unlike
the Linux `ls` command).
If you don't want it to list recursively, you can do:

    rclone ls --max-depth 1 aubox_phyletica:lab-CVs

To list only the directories in a folder (which is non-recursive by default),
you can run:

    rclone lsd aubox_phyletica:lab-CVs

## Copying files

The basic syntax for using rclone's `copy` command is:

    rclone copy source:path/to/source dest:path/to/destination

For example if you wanted to copy the file `my-fancy-CV.pdf` from the current
directory on your computer to the `lab-CVs` folder in our shared lab Box
folder, you would run:

    rclone copy my-fancy-CV.pdf aubox_phyletica:lab-CVs

The same syntax will work for copying a folder.

## Example bash script

When copying a large amount of data, it can be useful to
write a Bash script to do the copying.
Here's an example of a Bash script I used to backup the demultiplexed sequence
reads for a project.
Because I wrote a script to do it, I could submit it as a job on the cluster,
so I didn't have to wait for the copy to finish.

```bash
create it

#! /bin/bash

set -e

# Create a variable for the Box backup destination folder
core_backup_path="aubox_phyletica_data:abronia-sternotherus-rad/core-backup"

# Use rclone to check if the destination folder exists, and if it doesn't, #
# create it
if ! rclone lsd "$core_backup_path" > /dev/null 2>&1
then
    rclone mkdir "$core_backup_path"
fi

# Loop over all the files I want to backup to Box
for src_path in "../data/reads-by-sample" "../data/reads-by-sample-decloned"
do
    # Create the name of a subfolder to which to backup this file
    dir_name="$(basename "$src_path")"
    backup_dir_name="abronia-${dir_name}"
    backup_path="${core_backup_path}/${backup_dir_name}"

    # If the subfolder doesn't exist, create it
    if ! rclone lsd "$backup_path" > /dev/null 2>&1
    then
        rclone mkdir "$backup_path"
    fi

    # Use rclone to copy this file to the subfolder
    echo "Starting rclone copy with the following command:"
    echo "  rclone copy \"$src_path\" \"$backup_path\""
    rclone copy "$src_path" "$backup_path"
    echo "Rclone copy finished!"
done
```

## Mounting a Box folder

The rclone commands can be a bit cumbersome,
so sometimes it's easier to mount a Box folder and then
use the normal Linux commands to move stuff around.

The `mount` command of rclone has lots of options that are well documented, but
here's the mounting command that has worked well for me. This command assumes
there is an empty `phyletica-box` directory in your home directory of the
machine you are currently working on (this could be your laptop or a remote
machine, like Easley):

    rclone mount \
        --allow-non-empty \
        --config="${HOME}/.config/rclone/rclone.conf" \
        --daemon \
        --vfs-cache-mode writes \
        aubox_phyletica:/ ~/phyletica-box

This is too much for me to remember and type, so I have added the following
Bash code to the `.bashrc` file in my home directory. This defines the
functions `phyboxmount` and `phyboxunmount` to mount and unmount the
`phyletica` and `phyletica-data-backup` Box folders:

```bash
# functions to mount and unmount phyletica Box folder

export phybox_path="${HOME}/phyletica-box"
export phydatabox_path="${HOME}/phyletica-data-box"

function phyboxmount () {
    if ! mountpoint -q "$phybox_path"
    then
        mkdir -p "$phybox_path"
        rclone mount \
            --allow-non-empty \
            --config="${HOME}/.config/rclone/rclone.conf" \
            --daemon \
            --vfs-cache-mode writes \
            aubox_phyletica:/ "$phybox_path"
    fi
}

function phydataboxmount () {
    if ! mountpoint -q "$phydatabox_path"
    then
        mkdir -p "$phydatabox_path"
        rclone mount \
            --allow-non-empty \
            --config="${HOME}/.config/rclone/rclone.conf" \
            --daemon \
            --vfs-cache-mode writes \
            aubox_phyletica_data:/ "$phydatabox_path"
    fi
}

function phyboxunmount () {
    if mountpoint -q "$phybox_path"
    then
        fusermount -u "$phybox_path"
    fi
}

function phydataboxunmount () {
    if mountpoint -q "$phydatabox_path"
    then
        fusermount -u "$phydatabox_path"
    fi
}
```

Once this is in your `.bashrc` file, you should be able to mount
our shared Phyletica Lab Box folder with this simple command:

    phyboxmount

and unmount it with

    phyboxunmount

Likewise you can mount/unmount our shared Phyletica Lab Box folder for backing
up data using:

    phydataboxmount
    phydataboxunmount
