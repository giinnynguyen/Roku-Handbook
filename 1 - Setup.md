# 1. About Roku
As an OTT video streaming set-top box developed by Roku, Inc. (A set-top box is a device used to turn a regular TV into a Smart TV).

Roku runs on its dedicated operating system (Roku OS), and applications running on this platform are called Roku channels.

Note: OTT stands for Over-The-Top, referring to services that deliver content (video, audio, messaging, calls) directly via an internet connection, bypassing traditional broadcasting infrastructures such as cable, satellite, or cellular networks.

OTT Video examples: Netflix, Disney+, YouTube, Amazon Prime Video, Apple TV+, etc.

![CTV: Connected TV](https://im8lr.wordpress.com/wp-content/uploads/2026/09/8e123440-7a73-45e1-b7b5-b6ac14f96279-16572-00000bb9c1875985_file.jpg)

Roku features a 10-foot UI design (referred to as a 10ft device), which is the standard design layout optimized for TV screens.

The 10ft UI utilizes large text display, relies on a remote control for navigation, and heavily centers around a key concept called focus.

(Whichever UI element you navigate to gains focus, and you click "OK" on the remote to select it. Action buttons are commonly referred to as CTAs—Calls To Action).

Roku OS is a Linux-based operating system customized specifically for streaming purposes, written in C++. Each channel on Roku OS runs inside a BrightScript virtual machine, which operates as a sandbox environment so that if an application crashes, it will not bring down the entire system. The BrightScript virtual machine functions similarly to a JavaScript engine, but it utilizes its own proprietary UI framework composed of SceneGraph and BrightScript.

When developing a Roku channel, you use BrightScript and SceneGraph as your programming languages. These two tools work similarly to HTML and JS in web development: SceneGraph acts as the UI rendering engine, while BrightScript handles business logic, animations, data fetching, modeling, parsing, and more.

Once you finish coding your Roku app, you deploy it to the Roku Channel Store, which requires compliance with Roku’s review and compliance guidelines known as Roku Certification.

After publishing the app, you will receive a direct channel link. You simply log in to your Roku account (the account linked to your physical Roku device), access this link, and click "Add Channel." The application will instantly synchronize and appear on your Roku device.

# 2. Hardware Requirements for Roku Development
A laptop (either Mac or Windows)<br>
A Roku device + remote + headphones (included in the box)
![Roku](https://im8lr.wordpress.com/wp-content/uploads/2026/09/fc9ed424-73f9-47da-a2e1-ea8b818a1772-16572-00000bb828882496_file.jpg)

A HDMI cable
![HDMI](https://im8lr.wordpress.com/wp-content/uploads/2026/09/8d6797ab-7f4d-4b85-a1d4-20dde8f6f168-16572-00000bb8479865c2_file.jpg)

An HDMI video capture card
![Capture](https://im8lr.wordpress.com/wp-content/uploads/2026/09/bc84d62f-4ea2-42e6-aa0d-744120bc5570-16572-00000bb8699199a7_file.jpg)

_Optional) An external monitor (using dual monitors makes coding much more comfortable—one screen for your code, and the other for displaying the Roku output).

Note: Roku currently offers three tiers ranging from high-end to low-end: Roku Ultra, Roku Express, and low-end models. Prices vary, and devices can be ordered directly from the official Roku website.

If you don't have a physical device, you can use a simulator (e.g., the brs-desktop simulator). However, physical hardware is still required for final testing to pass certification._

3. Setting Up Sideloading:
Normally, deploying an app to a Roku device requires passing Roku Certification and publishing it to the Channel Store. Sideloading allows you to upload a development channel directly to your Roku device for testing during the development process.

Step-by-step:
Plug the Roku into a power source -> the Roku indicator light should turn on as shown below:

Plug the HDMI cable into the Roku port, connect the other end to the HDMI video capture card, and plug the capture card into a USB port on your laptop.

Open your laptop's camera app:

On Windows laptops, you will see an icon in the top right corner to switch to the video capture device. Once switched, if you see the Roku screen displayed, the connection is successful.

On Mac, the built-in camera app will mirror or invert the video capture feed, so Mac users will need to download and use OBS Studio to stream the feed: https://obsproject.com/

4. To enable sideloading, you need to turn on Developer Mode by following the steps provided here: https://developer.roku.com/dev/docs/first-steps

Important Note: Your computer and the Roku device must be connected to the same local network for sideloading to work.

The official Roku guide explains how to deploy a .zip file directly to your Roku's IP address.

(I will cover how to deploy Roku apps using Node.js in the next article).

# 4. Ports:

Two important ports used during the development process are 8085 and 8086.

Port 8085 (telnet) — BrightScript debug console. Runtime errors, print output, and stack traces appear here. Keep a telnet session open whenever you sideload.

Port 8060 (HTTP, ECP) — External Control Protocol. Send keypresses, query device info, and launch channels programmatically. Useful for automation and integration testing.

# 5. Tools:
IDE: You can use VS Code or Cursor.

Install the BrightScript extension: https://marketplace.visualstudio.com/items?itemName=RokuCommunity.brightscript

Roku Developer Tools: https://devtools.web.roku.com/

Some tools I frequently use:

Roku Remote Tool: To type text using your laptop keyboard instead of the physical remote.

RALE (Roku Application Live Inspector): To inspect and edit the UI without rebuilding the app, similar to HTML Developer Tools in web browsers.

Resource Monitor: To check performance and monitor Rendezvous calls.

Violetbug: https://appimage.github.io/violetbug/

Instead of using the Cursor/VS Code debug console, you can debug through port 8085 in Violetbug for a more intuitive graphical interface.

Charles Proxy: https://www.charlesproxy.com/

To inspect API data, mock data, block APIs, and simulate slow network conditions.
