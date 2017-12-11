Getting started with BloodHound is very simple. Once complete, head over to the [Data Collection](https://github.com/adaptivethreat/Bloodhound/wiki/Getting-started) section to start collecting data, or check out the included database using BloodHound.

***


# Windows

1. Download and install [neo4j community edition](https://neo4j.com/download/other-releases/#releases).

    Optional: [configure the REST API to accept remote connections](http://neo4j.com/docs/operations-manual/current/security/#security-server) if you plan to run neo4j and the PowerShell ingestor on different hosts.

2. Clone the BloodHound GitHub repo.

    `git clone https://github.com/adaptivethreat/Bloodhound`

3. Start the neo4j server, pointing neo4j to the provided sample graph database.
4. Run BloodHound.exe from the release found [here](https://github.com/adaptivethreat/BloodHound/releases) or [build BloodHound from source](https://github.com/adaptivethreat/Bloodhound/wiki/Building-BloodHound-from-source).
5. Authenticate to the provided sample graph database at bolt://localhost:7687. The username is "neo4j", and the password is "BloodHound".

You're now ready to get started with [data collection!](https://github.com/adaptivethreat/Bloodhound/wiki/Data-Collection-Intro)

***


# Linux

For much better instructions on setting up BloodHound on Linux, see this blog post: [https://stealingthe.network/quick-guide-to-installing-bloodhound-in-kali-rolling/](https://stealingthe.network/quick-guide-to-installing-bloodhound-in-kali-rolling/)

1. Download and install [neo4j community edition](https://neo4j.com/download/).

    Optional: [configure the REST API to accept remote connections](http://neo4j.com/docs/operations-manual/current/security/#security-server) if you plan to run neo4j and the PowerShell ingestor on different hosts.

2. Clone the BloodHound GitHub repo.

    `git clone https://github.com/adaptivethreat/Bloodhound`

3. Start the neo4j server, pointing neo4j to the provided sample graph database.
4. Run BloodHound from the release found [here](https://github.com/adaptivethreat/BloodHound/releases) or [build BloodHound from source](https://github.com/adaptivethreat/Bloodhound/wiki/Building-BloodHound-from-source).

    `./BloodHound`

5. Authenticate to the provided sample graph database at bolt://localhost:7687. The username is "neo4j", and the password is "BloodHound".

You're now ready to get started with [data collection!](https://github.com/adaptivethreat/Bloodhound/wiki/Data-Collection-Intro)

***


# OSX

1. Download and install [neo4j community edition](https://neo4j.com/download/).

    Optional: [configure the REST API to accept remote connections](http://neo4j.com/docs/operations-manual/current/security/#security-server) if you plan to run neo4j and the PowerShell ingestor on different hosts.

2. Clone the BloodHound GitHub repo.

    `git clone https://github.com/adaptivethreat/Bloodhound`

3. Start the neo4j server, pointing neo4j to the provided sample graph database.
4. Run the BloodHound App from the release found [here](https://github.com/adaptivethreat/BloodHound/releases) or [build BloodHound from source](https://github.com/adaptivethreat/Bloodhound/wiki/Building-BloodHound-from-source).
5. Authenticate to the provided sample graph database at bolt://localhost:7687. The username is "neo4j", and the password is "BloodHound".

You're now ready to get started with [data collection!](https://github.com/adaptivethreat/Bloodhound/wiki/Data-Collection-Intro)