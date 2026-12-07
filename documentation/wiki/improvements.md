# **Improvements**

This file features a list of general improvement ideas that came up over the creation process.

- ### **Construction**
  - **Frame**
    - _Reusability of nut slots_: The cover sheets of the machine are mounted to it using screws and nuts in slots of the frame pieces A1.1/A1.2/A1.3  
    The problem is these slots and the nuts tolerance leads to some of them being impossible to slot in or even worse, them falling out in the attempt to be screwed, meaning you have a nut flying around in the drivers electronics. In future projects like these, nut inserts that can be melted into the parts should be preferred in situations like this one
    - _Unevenness_: The whole frame, even with the proper care taken during the application of the adhesive, started to become a little uneven. Nothing that could not be solved with the application of small rubber pads, however for the next frame like this, further construction action has to be taken to compensate for this effect

- ### **Electronics**
  - _Overall cable management_: Even though cable management has been pretty planned out with this project, the mess started to pile up throughout the project. It has not reached unmanageable/unreasonable amounts, but as a general improvement idea, some approaches can be made:
    - _PCB Integration_: Design a power-distribution or other purpose PCB in an attempt to safe space and cable management mess
    - _Cable management construction_: Think cable management through even harder and design whole parts that can be used to improve cable management
  - _GPIO Protection_: The machine exposes pins of the Raspberry Pi directly outwards. While this is less of an issue with the newer versions of the Raspberry Pi, those pins are still highly vulnerable to spikes in voltage etc.  
  In the future, appropriate protection measures have to be made, among the best probably being using I/O extenders that use a bus