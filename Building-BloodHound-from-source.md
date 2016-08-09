#Windows

1. [Install NodeJS.](https://nodejs.org/en/download/)
2. Install electron-packager

    `npm install -g electron-packager`
3. Clone the BloodHound GitHub repo.

    `git clone https://github.com/adaptivethreat/Bloodhound`
4. From the root BloodHound directory, run 'npm install'

    `npm install`
5. Build BloodHound with 'npm run winbuild'

    `npm run winbuild`

***

#Linux

1. [Install NodeJS.](https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions)

    **Note**: If running in Kali or another Debian derivative, you also need to either install nodejs-legacy or softlink node to nodejs:

    `sudo apt-get install nodejs`
OR
    `ls -s /usr/bin/nodejs /usr/bin/node`
2. Install electron-packager

    `npm install -g electron-packager`
3. Clone the BloodHound GitHub repo.

    `git clone https://github.com/adaptivethreat/Bloodhound`
4. From the root BloodHound directory, run 'npm install'

    `npm install`
5. Build BloodHound with 'npm run linuxbuild'

    `npm run linuxbuild`

***

#OSX

1. [Install NodeJS.](https://nodejs.org/en/download/)
2. Install electron-packager

    `npm install -g electron-packager`
3. Clone the BloodHound GitHub repo.

    `git clone https://github.com/adaptivethreat/Bloodhound`
4. From the root BloodHound directory, run 'npm install'

    `npm install`
5. Build BloodHound with 'npm run macbuild'

    `npm run macbuild`