# Services
We have decided on having 3 differing services. All of them communicating with eachother through HTTP.
- Image
- Processing
- GUI

## Image / Camera
The camera sends images to the processing service.

## Processing
The processing service is the part of the application that detects the heatpoints on the send image.
It then opens an endpoint for the GUI to access the processed data.

## GUI
The GUI fetches new data every 5 seconds from the processing service endpoint.
It then displays that information on a Website.
![WhatsApp Bild 2024-11-21 um 15 59 35_7d87966d](https://github.com/user-attachments/assets/72cf2457-c7ae-401c-944c-d714821be9ff)
