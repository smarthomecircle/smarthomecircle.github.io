---
title: "I Built My Own HomeView for Home Assistant – Completely Local!"
author: 'Amrut Prabhu'
categories: ''
tags: [Home Assistant, ESPHome, ESP32-P4, Waveshare, Tessera, DIY]
photo-credits:
applaud-link: 2021/spring-boot-stream-kafka.json
date: '2026-12-17'
draft: false
autoAds: true
summary: 'I built a HomeView-inspired smart home display using a Waveshare ESP32-P4 touchscreen, a custom 3D-printed stand and Tessera to control Home Assistant devices completely locally.'
imageUrl: /static/images/2026/diy-homeview/cover.webp
youtubeLink: "https://www.youtube.com/embed/7NptErTmoRs"
suggestedArticles:
  - title: "A Local E-Paper Dashboard for Home Assistant "
    url: "https://smarthomecircle.com/seeed-studio-xiao-epaper-dashboard-home-assistant"
  - title: "How to Build a Smart Home Dashboard for Home Assistant with Elecrow ESP32-P4 and ESPHome LVGL"
    url: "https://smarthomecircle.com/elecrow-10-inch-esp32-p4-esphome-lvgl-home-assistant-dashboard"
  - title: "A Rotary Display as My Home Assistant Knob: Elecrow CrowPanel 2.1"
    url: "https://smarthomecircle.com/elecrow-2-1-rotary-display-esphome-home-assistant-controller"


---

<TOCInline toc={props.toc} asDisclosure /> 

I built this HomeView-inspired smart home display using an ESP32-P4 touchscreen and a custom 3D-printed stand to control various devices in Home Assistant.

With this display, I'm able to control my lights, blinds, thermostat, robot vacuum cleaner and music playback. It also automatically displays the camera feed when someone rings my doorbell and acts as a local voice assistant.

All of this works locally with Home Assistant, without any cloud APIs or subscriptions.

## Hardware Used

For this project, I made use of a 7-inch ESP32-P4 touchscreen display from Waveshare.

The display comes with:

-   7-inch touchscreen
    
-   ESP32-P4 processor
    
-   Built-in microphone and speakers
    
-   Expansion port for external sensors
    
-   USB-C power input
    
-   Back cover enclosing the electronics
    

Having a back cover already included meant that I didn't have to design an enclosure for the display.

**Components used in this project:**

  ![Waveshare 7-inch ESP32-P4 Display](/static/images/2026/diy-homeview/7-inch-display.webp)

<AffiliateLinks 
  title="Waveshare 7-inch ESP32-P4 Display" 
  links={[
    { store: "AliExpress", url: "https://s.click.aliexpress.com/e/_c390nrsZ" },
    { store: "Amazon (Worldwide)", url: "https://link.amazon/B02ecuj7m" },
    { store: "Amazon (Germany)", url: "https://link.amazon/B0bUb3MNQ" }
  ]}
/>   
    
  ![90 degrees angle USB-C Cable](/static/images/2026/diy-homeview/90-degrees-usb-c-cable.webp)

<AffiliateLinks 
  title="Right-angle USB-C Cable" 
  links={[
    { store: "AliExpress", url: "https://s.click.aliexpress.com/e/_c3Le2lFn" },
    { store: "Amazon (Worldwide)", url: "https://link.amazon/B05W7RZAq" },
    { store: "Amazon (Germany)", url: "https://link.amazon/B0dRF0p1N" }
  ]}
/>   
    
   ![U-shaped USB-C Connector](/static/images/2026/diy-homeview/u-shared-usb-c-connector.webp)

<AffiliateLinks 
  title="U-shaped USB-C Connector" 
  links={[
    { store: "AliExpress", url: "https://s.click.aliexpress.com/e/_c34EAG1P" },
    { store: "Amazon (Worldwide)", url: "https://link.amazon/B07n1a8T5" },
    { store: "Amazon (Germany)", url: "https://link.amazon/B0jb7aJsU" }
  ]}
/>   
    
-   [3D Printed Stand – Model Files](https://www.printables.com/model/1947800-diy-homeview-waveshare-7-inch-esp32-p4)
    

## Designing the 3D Printed Stand

I designed a custom 3D model for the stand, taking inspiration from the HomeView design. The cylindrical tube is hollow, allowing the USB-C cable to pass through it and remain hidden.

I initially tried using a U-shaped USB-C connector, but it was still visible from the front. I eventually went with a right-angle USB-C cable, which gave the device a much cleaner appearance.

Another problem I faced was that the 3D-printed stand was too lightweight to support the display.

To solve this, I made the base hollow and filled it with sand before sealing it with a bottom cover. This added enough weight to make the stand sturdy and stable.

You can download the [3D model files here](https://www.printables.com/model/1947800-diy-homeview-waveshare-7-inch-esp32-p4) and modify the design based on your requirements.

## Building the User Interface Using Tessera

To build the user interface for the display, I made use of **Tessera**, an open-source project that allows you to create custom interfaces for ESP32-based displays by simply dragging and dropping UI elements.

Once installed in Home Assistant, it provides access to your Home Assistant entities, making it easy to build your own dashboard without manually writing ESPHome YAML or LVGL code.

I've already covered how to install Tessera and build custom interfaces in my previous video.

<VideoEmbed 
  videoId="FGLKnZxmjqo" 
  title="How To Build ESP32 Dashboard With NO Code" 
  width="half" 
/>

## Using the Display as a Local Voice Assistant

Since the display comes with a built-in microphone and speakers, I also configured it to act as a Home Assistant voice assistant using the Voice Assistant plugin available in Tessera.

Once configured, the display appears under the ESPHome integration in Home Assistant, where you can select your voice assistant pipeline and wake word.

This allows me to control my smart home using voice commands completely locally.

## Displaying the Doorbell Camera Feed

I also created an automation in Home Assistant that automatically opens the camera feed on the display whenever someone rings my doorbell.

This allows me to quickly see who is outside without having to reach for my phone.

Hope you liked this build.
Consider subscribing to my channel here : https://www.youtube.com/@SmartHomeCircle