Welcome to the MITRE-Attacked wiki!

Reconnaissance
  Active Scanning
    sourcetype=* action=* | iplocation src_ip | eventstats dc(dest_port) AS portCount by src_ip | where portCount > 500  | stats  count As "Ports Scanned" by Country,City,src_ip  | sort  -"Ports Scanned"
  Gather Victim Host Information
  Gather Victim Identity Information
  Gather Victim Network Information
  Gather Victim Org Information
  Phishing for Information
  Search Closed Sources
  Search Open Technical Databases
  Search Open Websites/Domains
  Search Victim-Owned Websites
Resource Development
Initial Accesss