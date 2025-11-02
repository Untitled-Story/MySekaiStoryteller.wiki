Welcome to the tutorial section of MySekaiStoryteller. Next, we will learn all the core content of this program.

## I. Overview

MySekaiStoryteller presents content by reading `*.sekai-story.json` files with a specific structure.

In the design, MySekaiStoryteller adheres to the idea that "all operations are Snippets". Simply put, a Snippet is a "segmented action". Just like its translation "segment", MySekaiStoryteller realizes a series of actions by "stitching" together individual Snippets.

Let's use a more intuitive metaphor for easier understanding. For example, when we perform "picking up a cup to drink water" in reality, we often go through a series of actions: "spot the cup", "stretch out the arm", "pick up the cup", "drink water", and "put down the cup". Similarly, in MySekaiStoryteller, each of these actions is a Snippet.

By editing these Snippets, we can adjust various elements such as the speed when "stretching out the arm", what's in the cup, etc. We can also adjust the order or existence of different actions, and even add actions like burping immediately after "putting down the cup" or holding it in and burping later.

Of course, we can't really implement such a detailed "picking up a cup to drink water" action in MySekaiStoryteller.

In any case, understanding the concept that "a Snippet is a segment" will help you more conveniently edit Snippets and use the software MySekaiStorywriter.

Getting back to the point, MySekaiStoryteller has designed the following functional Snippet structures:

- ChangeLayoutMode (modify character presentation mode)
- ChangeBackgroundImage (modify background image)
- LayoutAppear (present a character)
- LayoutClear (hide a character)
- Talk (character dialogue)
- HideTalk (hide dialogue)
- Move (move a character)
- Motion (execute a character's action)
- Telop (subtitle)
- BlackIn (fade in from black)
- BlackOut (fade out to black)

Next, we will proceed with the preparation work.

## II. Preparation

Before starting to edit Snippets, you need to obtain relevant resources (such as character models, background images, etc.).

You can get character models from [here](https://sekai.best/l2d) and background images from [here](https://www.sekaipedia.org/wiki/Category:Dialogue_images).

If you use the Sekai Viewer website, you can select the model you need, click "Display", and then download it; if you use the software MySekaiStorywriter, you can directly Add the required model in the "Library". After downloading a model using the Sekai Viewer website, you must unzip it before importing.

Similarly, if you use the SekaiPedia website, you can directly select and download the image you need; the software MySekaiStorywriter cannot directly Add web images for the time being.

After completing the above work, you can open your editor, create a new `hello.sekai-story.json` file (the name is an example), and set the JSON Schema to:

`https://raw.githubusercontent.com/Untitled-Story/MySekaiStoryteller/refs/heads/master/sekai-story.schema.json`

This way, you can conveniently write a compliant .sekai-story.json file.

> [!TIP]
> If you are using the software MySekaiStorywriter, you can ignore the above JSON Schema setting and directly read the next chapter.

## III. Write as I Do

First, in the directory where your `hello.sekai-story.json` is located, create two directories to store model files and image files — `models`, `voices`, and `images`.

The folder names are mandatory.

Then, place your background image (e.g., bg.png) in `images/` and the model (e.g., v2_17kanade_casual) in `models/`. You will have the following folder structure:

```
*
├── hello.sekai-story.json
├── images/
│   └── bg.png
├── models/
│   └── v2_17kanade_casual/
│       ├── v2_17kanade_casual_t08.model3.json
│       ├── v2_17kanade_casual_t08.moc3
│       └── ...
└── voices/
    ├── 1.wav
    └── 2.ogg
```

For easier understanding, we will use downloading from the website as an example.

For example, when you try to download the model `07airi_wedding/07airi_wedding_t01` from the website, you will get a compressed file. You must unzip all its files and folders into the `models` folder at the same level as the JSON file you created earlier. That is, the folder where your JSON file is located should contain the `models` folder, and your model must be unzipped into the `models` folder.

After completing this step, you will find that the unzipped model files contain multiple model JSON files. For example, after unzipping the model `07airi_wedding/07airi_wedding_t01`, there will be `07airi_wedding_t01.model3.json` and `07airi_wedding_t01.physics3.json`.

It should be noted that only the model JSON files whose names end with `model` are the real model files. That is, if you are writing a story with code and using this model, the `model` name in your JSON file should be `07airi_wedding_t01.model3.json`.

It is important to note that the name of a model is generally at the beginning of its model JSON file name. For example, in the model file `07airi_wedding_t01.model3.json`, `07airi_wedding_t01` is the real name of this model. If you are writing a story using the software MySekaiStorywriter, you should check whether the model name in the "Your Models" option of the software's "Library" is correct.

If you are writing a story with code, you need to pay special attention that the paths of model files and image files in the JSON file must strictly match the paths in the file explorer.

After the v0.2 update, support for lip-sync was added. You can add audio files in the `voices` folder for lip-sync. Please refer to the Talk section below.

> [!TIP]
> It is worth noting that if you choose to use the software MySekaiStorywriter, you don't need to edit the JSON file directly;
>
> In the software MySekaiStorywriter, you can skip the step of writing the JSON file and directly start editing Snippets.
>
> If you are using the software MySekaiStorywriter, after preparing the background images and models, you can directly jump to Section 3 of this chapter to read the Snippet usage instructions.

Next, start writing your `.sekai-story.json` file.

### 1. Data Definition

First, you need to tell the program which files you have loaded. Therefore, you need to define two fields: `models` and `images`. The specific writing is as follows:

```json
{
  ...,
  "models": [
    {
      "id": 0,
      "model": "v2_17kanade_casual/v2_17kanade_casual_t08.model3.json"
    },
  ],
  "images": [
    {
      "id": 0,
      "image": "bg.png"
    }
  ],
  ...
}
```

It should be noted that the path here is a relative path relative to `models` and `images`.

Here, `id` is the most important field for writing Snippets next.

### 2. Snippet

The most important part of the file is the Snippet. You need to implement all functions through different types of Snippets. Let's take setting the presentation mode and background image as examples:

First, you need to add a `snippets` field to your JSON, which is a list, as follows:

```json
{
  ...,
  "snippets": []
}
```

Each Snippet is defined by a different data body. First, set the initial presentation mode through `ChangeLayoutMode`:

```json
{
  ...,
  "snippets": [
    {
      "type": "ChangeLayoutMode",
      "wait": true,
      "delay": 0,
      "data": {
        "mode": "Normal"
      }
    },
  ]
}
```

The `type` field describes the type of Snippet, the `wait` field specifies whether the next Snippet should be executed after this Snippet is completed, and the `delay` field specifies how many seconds to wait before executing this Snippet. These fields are common to each Snippet.

The `data` field describes the execution of `ChangeLayoutMode`, and the structure within `data` is unique to each Snippet. `data.mode` being `Normal` means setting the `LayoutMode` to normal mode.

In the software MySekaiStorywriter, you only need to modify the `data` of the Snippet without editing the code. Its editing logic is consistent with directly writing code.

The usage of other Snippets will be supplemented in the next chapter.

> [!TIP]
> When executing multiple Snippets at the same time, the last Snippet should be set to wait (which can be understood as proceeding simultaneously with the next action like in PPT), and the `wait` field of the other Snippets should be set to `false`.
>
> If delayed execution is required, the `delay` values of these snippets should be the same (unit: seconds).

## IV. Detailed Explanation of Snippet Parameters

In this chapter, you will learn the specific usage of all Snippet types mentioned in Chapter I. Unless otherwise specified, the parameters here refer to the `data` field in the Snippet.

### ChangeBackgroundImage (Modify Background Image)

| Parameter | Type   | Remarks                                     |
| --------- | ------ | ------------------------------------------- |
| imageId   | number | The `id` of the image specified in `images` |

### ChangeLayoutMode (Modify Character Presentation Mode)

| Parameter | Type        | Remarks |
| --------- | ----------- | ------- |
| mode      | LayoutModes | -       |

#### LayoutModes

| LayoutModes | Remarks                |
| ----------- | ---------------------- |
| Normal      | Single, double figures |
| Three       | Three figures          |

### HideTalk (Hide Dialogue)

Used to hide the dialogue box UI generated by Talk.

It should be noted that HideTalk has no `data` field.

### LayoutAppear (Present Character)

Make the character appear and perform actions and expressions (if any).

| Parameter | Type        | Remarks                                     |
| --------- | ----------- | ------------------------------------------- |
| modelId   | number      | The `id` of the model specified in `models` |
| from      | PositionRel | Movement start point                        |
| to        | PositionRel | Movement end point                          |
| motion    | string      | Body movement                               |
| facial    | string      | Facial expression                           |
| moveSpeed | MoveSpeed   | Movement speed                              |
| hologram  | boolean     | Enable hologram effect                      |

#### PositionRel

| Parameter | Type   | Remarks  |
| --------- | ------ | -------- |
| side      | Sides  | Position |
| offset    | number | Offset   |

#### Sides

| Sides  | Remarks |
| ------ | ------- |
| Center | Center  |
| Left   | Left    |
| Right  | Right   |

#### MoveSpeed

| MoveSpeed | Remarks         |
| --------- | --------------- |
| Slow      | Slow (700ms)    |
| Normal    | Normal (500ms)  |
| Fast      | Fast (300ms)    |
| Immediate | Immediate (0ms) |

### LayoutClear (Hide Character)

Make the character disappear from the stage.

| Parameter | Type        | Remarks                                     |
| --------- | ----------- | ------------------------------------------- |
| modelId   | number      | The `id` of the model specified in `models` |
| from      | PositionRel | Movement start point                        |
| to        | PositionRel | Movement end point                          |
| moveSpeed | MoveSpeed   | Movement speed                              |

#### PositionRel

| Parameter | Type   | Remarks  |
| --------- | ------ | -------- |
| side      | Sides  | Position |
| offset    | number | Offset   |

#### Sides

| Sides  | Remarks |
| ------ | ------- |
| Center | Center  |
| Left   | Left    |
| Right  | Right   |

#### MoveSpeed

| MoveSpeed | Remarks         |
| --------- | --------------- |
| Slow      | Slow (700ms)    |
| Normal    | Normal (500ms)  |
| Fast      | Fast (300ms)    |
| Immediate | Immediate (0ms) |

### Motion (Execute Character Action)

Make the specified character on the stage perform an action.

| Parameter | Type   | Remarks                                     |
| --------- | ------ | ------------------------------------------- |
| modelId   | number | The `id` of the model specified in `models` |
| motion    | string | Body movement                               |
| facial    | string | Facial expression                           |

## Move (Move Character)

Make the specified character on the stage move.

| Parameter | Type        | Remarks                                     |
| --------- | ----------- | ------------------------------------------- |
| modelId   | number      | The `id` of the model specified in `models` |
| from      | PositionRel | Movement start point                        |
| to        | PositionRel | Movement end point                          |
| moveSpeed | MoveSpeed   | Movement speed                              |

#### PositionRel

| Parameter | Type   | Remarks  |
| --------- | ------ | -------- |
| side      | Sides  | Position |
| offset    | number | Offset   |

#### Sides

| Sides  | Remarks |
| ------ | ------- |
| Center | Center  |
| Left   | Left    |
| Right  | Right   |

#### MoveSpeed

| MoveSpeed | Remarks         |
| --------- | --------------- |
| Slow      | Slow (700ms)    |
| Normal    | Normal (500ms)  |
| Fast      | Fast (300ms)    |
| Immediate | Immediate (0ms) |

### Talk (Character Dialogue)

Display the dialogue box UI for dialogue.

| Parameter | Type   | Remarks                                            |
| --------- | ------ | -------------------------------------------------- |
| speaker   | string | Speaker                                            |
| content   | string | Dialogue content                                   |
| modelId   | int    | `-1` for none, the model requiring lip-sync        |
| voice     | string | Corresponding audio file in the `voices` directory |

### Telop (Subtitle)

| Parameter | Type   | Remarks          |
| --------- | ------ | ---------------- |
| content   | string | Subtitle content |

### BlackIn (Fade In from Black)

| Parameter | Type   | Remarks       |
| --------- | ------ | ------------- |
| duration  | number | Duration time |

### BlackOut (Fade Out to Black)

| Parameter | Type   | Remarks       |
| --------- | ------ | ------------- |
| duration  | number | Duration time |
