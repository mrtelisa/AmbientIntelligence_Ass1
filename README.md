# Smart Mirror Ontology

OWL ontology, with SWRL rules, that models a smart bathroom mirror: its users, sensors, personal care products, medicines and environment. Built with **Protégé**.

> First assignment of the Ambient Intelligence course (2nd year, 1st semester), MSc Robotics Engineering, University of Genoa.

## Scenario

The smart mirror:
- turns the light on and off based on presence detection (PIR sensor);
- recognizes the user's activities and the products or medicines in use, through RFID and a camera;
- suggests the next step of the skincare routine, avoiding repeated suggestions (e.g. with `alreadyBrushed`);
- assesses the skin condition with the camera and recommends suitable products;
- reminds the user to take medicines, and warns when a product or medicine is about to expire;
- lets the user interact by voice, through microphones.

The ontology is meant for smart home, smart health and assistive technology applications.

## TBox: ontology structure

### Classes

The main classes are `User`, `SmartMirror`, `Bathroom`, `Light`, `Sensor`, `Product`, `Medicine`, `Activity` and `SkinCondition`, with these subclasses:

| Class | Subclasses |
|---|---|
| `Sensor` | `CameraSensor`, `PIRSensor`, `RFIDReader`, `Microphone` |
| `Product` | `Cleanser`, `Serum`, `Sunscreen`, `Cream` (with creams classified by purpose: hydrating, moisturizing, night) |
| `Activity` | `WashingFace`, `BrushingTeeth`, `ApplyingProduct`, `TakingMedicine`, `Standing` |
| `SkinCondition` | `DrySkin`, `OilySkin`, `NormalSkin`, `Redness` |

Several classes are also defined through property restrictions, for example on what each sensor can detect or recognize.

### Object properties (15)

They link sensors, the mirror, the user and the products. Some examples:

| Property | Domain → Range |
|---|---|
| `detectsPresence` | PIR sensor → User |
| `recognizesProduct` | RFID reader → Product |
| `detectsSkinCondition` | Camera → Skin condition |
| `takesMedicine` | User → Medicine |
| `suggestsProduct`, `reminds` | Smart mirror → Product, Medicine |
| `controlsLight` | Smart mirror → Light |

### Data properties (11)

Literal attributes, for example:
- `hasRoutineStepOrder`: position of a product in the skincare routine;
- `hasTime`: when a medicine must be taken;
- `hasDrynessLevel`: skin dryness percentage measured by the camera;
- `hasExpirationDateProduct`, `hasExpirationDateMedicine`, `isExpiredProduct`, `isExpiredMedicine`: expiration monitoring;
- `isLightOn`, `isInBathroom`, `alreadyBrushed`: state of the environment and of the routine.

## ABox: individuals

18 individuals describe an example scenario: the user Alice, the main bathroom with its mirror and light, the sensors (camera, PIR sensor, RFID reader), several skincare products, two medicines and a dry-skin condition, all connected by object and data property assertions.

## SWRL rules

| Rule | Behaviour |
|---|---|
| Turn on light | When the PIR sensor detects the user in the bathroom, the light is turned on |
| Turn off light + reset `alreadyBrushed` | When the user has left the bathroom after brushing their teeth, the light is turned off and the routine state is reset |
| Morning medical routine | If a medicine must be taken in the morning and the user has not brushed their teeth yet, the mirror reminds it |
| Medicine taken after reminder | Once the mirror has reminded a medicine, the user is recorded as taking it |
| Hydration for dry skin | If dry skin is detected, the mirror suggests a hydrating cream |
| Expiration of medicine / product | The expiration date is compared with the current date (SWRL date built-ins), and the item is marked as expired |

## Files

- `SmartMirror.rdf`: the ontology (OWL, RDF/XML).
- `Smart Mirror presentation.pptx`: presentation of the project.

## Usage

Open `SmartMirror.rdf` in [Protégé](https://protege.stanford.edu/) and start a reasoner that supports SWRL (e.g. Pellet) to see the inferred facts.
