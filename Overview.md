The aim of the project is to be able to build a functional racing drone from the ground up, with the end goal being to have multiple drone to hold a drone race.

The drone build can be broken down into 5 stages

- [Identifying the correct drone type](#identifying-the-correct-drone-type)
- [Compiling a components list](#compiling-a-components-list)
- [Assembly of components](#assembly-of-components)
- [Configuration of flight controller](#configuration-of-flight-controller)
- [Flight tests](#flight-tests)

## Identifying the correct drone type

There are a few different factors to consider when building a drone, and it's important to identify which kind of drone you are wanting to build and fly. For example, while most commercial drones are quadcopters (have 4 rotors), you may wish to have a drone with 5 or more rotors. Furthermore, most common drones will have their rotors positioned on the same horizontal plane and fixed in those positions, but you can also have drones that can angle their rotors for increased movement.

For our drone, we have chosen a quadcopter style drone with non-angled rotors, as this will be the first time the society has built and flown a drone, and these types of drones are significantly easier to build and fly for first timers.

## Compiling a components list

Primary components are those which are essential in order to build the functioning drone. Secondary components are not required but help immensely with construction or are good add-ons.

| Component        | Model      | Finalised | Type |
| :------------- |:-------------|:--------- | :---------- |
| Frame | [A250 Carbon Fibre](https://hobbyking.com/en_us/a250-carbon-fibre-racing-frame.html) | Yes | Primary |
| Propellers | [Hensyc Gemfan 5x3](https://www.amazon.co.uk/gp/product/B015H2YN62/) | Yes | Primary |
| Motors (CW) | [Multistar Elite CW](https://hobbyking.com/en_us/multistar-elite-2204-2300kv-multi-rotor-motor-cw-prop-adapter.html) | Yes | Primary |
| Motors (CCW) | [Multistar Elite CCW](https://hobbyking.com/en_us/multistar-elite-2204-2300kv-multi-rotor-motor-ccw-prop-adapter.html) | Yes | Primary |
| ESC's | [Afro Race Spec](https://hobbyking.com/en_us/afro-20a-race-spec-mini-esc-with-bec.html) | No | Primary |
| Power Distribution Board | [Hobby King PDB](https://hobbyking.com/en_us/hobby-king-quadcopter-power-distribution-board.html) | Yes | Primary |
| Battery | [Turnigy 1500mAh 3S 20C LiPoly](https://hobbyking.com/en_us/turnigy-1500mah-3s-20c-lipoly-pack-w-ec3-e-flite-compatible.html) | Yes | Primary |
| Battery Charger | [Turnigy 12v 2-3S](https://hobbyking.com/en_us/turnigy-12v-2-3s-basic-balance-charger.html) | Yes | Secondary |
| Flight Controller | [CC3D OpenPilot](https://hobbyking.com/en_us/cc3d-atom-openpilot-flight-control-board-authorized-vertical-pins.html) | No | Primary |
| Radio System | [Hobby King 2.4Ghz 6Ch Tx & Rx](https://hobbyking.com/en_us/hobby-king-2-4ghz-6ch-tx-rx-v2-mode-2.html) | No | Primary |
| Electrical Tape |  | Yes | Secondary |
| Cable Ties |  | Yes | Secondary |
| Bullet Connector Adapters | [C0002B RC Connector 3.5mm Male](https://www.ebay.co.uk/itm/C0002B-RC-Connector-3-5mm-Gold-Male-Bullet-to-2mm-2-0mm-Female-Bullet-Adapter-x3/401064997190) | Yes | Secondary |
| FPV |  | No | Secondary |
| VR Goggles |  | No | Secondary |

A full breakdown of why each component is necessary can be found on the [Component List](https://github.com/segcode/drone/wiki/Component-List) page

## Assembly of components

This will be the bulk of the project, and involves great attention to detail as if any small part of the drone doesn't work then it will not fly, or not fly properly. For example, when wiring up ESC's to motors, there is a difference in how you wire up CW and CCW motors, and getting these wrong will result in the drone not taking off.

A comprehensive set of tutorials will be written in the [Tutorials](https://github.com/segcode/drone/wiki/Tutorials) section of the wiki, covering the main sequence of assembly:

1. Motor and ESC connection
2. Motor installation
3. Frame build
4. Battery and PDB connection
5. ESC and PDB connection
6. ESC and flight controller installation
7. ESC and flight controller connection
8. Tidying up
9. RX installation
10. Battery installation
11. Propeller installation

## Configuration of flight controller

Once the drone has been assembled, the flight controller needs to be configured with controller software so that it's able to use the radio system, and control the ESC's as intended. As we are using an OpenPilot board, we will be using the [LibrePilot](https://www.librepilot.org/site/index.html) software to configure our drone.

Luckily, there is a [video tutorial](https://www.youtube.com/watch?v=W4_PzV1Lsaw) explaining how to configure a drone very similar to ours using the LibrePilot software, however there are a few notable exceptions to our build. These will be outlined in the [Configuration](https://github.com/segcode/drone/wiki/Configuration) section of the wiki.

## Flight tests

TODO