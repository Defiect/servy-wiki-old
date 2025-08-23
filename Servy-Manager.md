## Overview

<img width="986" height="593" alt="servy-gui-services" src="https://github.com/user-attachments/assets/85714626-5be7-4bf5-97e4-ba6a7805169e" />


<img width="986" height="593" alt="servy-gui-logs" src="https://github.com/user-attachments/assets/1c178875-7d5c-43e8-9b8d-2bac58cbf5f2" />

Servy Manager is a utility for Servy that provides a centralized interface to manage all services installed or imported into Servy.  

All services installed by Servy are persisted in a local database. Servy Manager displays these services and allows you to manage them easily:  

- Search installed or imported services  
- Install / Uninstall services  
- Start / Stop / Restart services  
- Remove services  
- Export configurations in XML / JSON
- Open and edit service configuration directly  
- Service Logs with search by log level, date and keyword

In addition, Servy Manager allows you to import service configurations (XML/JSON) into Servy's database without immediately installing them. You can choose to install these imported services later.



## Features

- Service listing: View all services installed or imported in Servy  
- Service control: Start, stop, and restart services  
- Service installation: Install services from configuration files, uninstall/remove services
- Export: Save service configuration in XML or JSON  
- Import: Import configurations without installation  
- Configuration editor: Open and edit service configurations  
- Search: Quickly find a specific service  
- Logs: Quickly search logs by log level, date and keyword


## Availability

Servy Manager is distributed in multiple editions to cover modern and older systems:  

- .NET 8.0 (recommended)  
  - Self-contained installer  
  - Self-contained portable (no installation required)
  - Does not require any .NET runtime

- .NET Framework 4.8 (for older systems)  
  - Installer package  
  - Portable package
  - Requires .NET Framework 4.8 Runtime  



## Usage

1. Launch Servy Manager  
2. Browse the list of services already installed or imported  
3. Use the context menu to:  
   - Start/stop/restart a service  
   - Open/edit a configuration  
   - Export a configuration to XML/JSON  
   - Import a configuration into the database  
4. To install a new service, import its configuration and then install it via the UI, or use Servy Configurator for interactive setup


## See Also

- [Servy Overview](./Home)  
- [Usage](./Usage)  
- [Export/Import Services](./Export-Import-Services)

