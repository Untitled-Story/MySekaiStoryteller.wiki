Welcome to the tutorial section of MySekaiStoryteller. Next, we will learn all the core content of this program.

## I. Overview

MySekaiStoryteller presents content by reading `*.sekai-story.json` files with a specific structure.
In the design phase, the concept that all operations are based on Snippets was established, and the following functional Snippet structures were designed:

- ChangeLayoutMode (Modify the character presentation mode)
- ChangeBackgroundImage (Modify the background image)
- LayoutAppear (Present the character)
- LayoutClear (Hide the character)
- Talk (Character dialogue)
- HideTalk (Hide the dialogue)
- Move (Move the character)
- Motion (Execute the character's action)
- Telop (Announcement)
- BlackIn (Fade in from black)  
- BlackOut (Fade out to black)

Next, let's step into the world of MySekaiStoryteller step by step through these Snippets.

## II. Preparation

Before starting to write Snippets, you need to obtain relevant resources (such as character models, background images, etc.).

You can obtain character models [here](https://sekai.best/l2d) and background images [here](https://www.sekaipedia.org/wiki/Category:Dialogue_images).
The specific operations will not be elaborated on in this chapter.

After completing the above work, you can open your editor, create a new `hello.sekai-story.json` file, and set the JSON Schema to:

`https://raw.githubusercontent.com/GuangChen2333/MySekaiStoryteller/refs/heads/master/sekai-story.schema.json`

In this way, you can conveniently write a compliant .sekai-story.json file.

## III. As I Write

First, you need to create two directories in the directory where your `hello.sekai-story.json` is located to store model files and image files —— `models` and `images`.

The folder names are mandatory.

Then, put your background image (such as bg.png) into `images/`, and the model (such as v2_17kanade_casual) into `models/`. You will have the following folder structure:

```
*
├── hello.sekai-story.json
├── images/
│   └── bg.png
└── models/
    ├── v2_17kanade_casual/
    │   ├── v2_17kanade_casual_t08.model3.json
    │   ├── v2_17kanade_casual_t08.moc3
    │   └── ...
```

Next, start writing your `hello.sekai-story.json`.

### 1. Metadata

Metadata, in the current version, refers to the `$schema` and `title` fields. The first field is provided for the editor to automatically set the schema.
The latter two fields correspond to your story title and story version respectively. Write as follows:

```json
{
  "$schema": "https://raw.githubusercontent.com/GuangChen2333/MySekaiStoryteller/refs/heads/master/sekai-story.schema.json",
  "title": "Hello World",
  ...
}
```

Among them, the `version` field must conform to the format of `vX.X.X` (where X is a number).

### 2. Data Definition

After completing the definition of metadata, you need to tell the program which files you have loaded. Therefore, you need to define two fields, `models` and `images`. Write as follows:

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

It should be noted that the paths here are relative paths relative to `models` and `images`.

Here, the `id` field is the most important field when you write Snippets later.

### 3. Snippets

The most important part of the file is the Snippets. You need to implement all functions through different types of Snippets. At the beginning of the story, start by setting the presentation mode and background image.

First, you need to add another `snippets` field to your JSON. It is a list, as follows:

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

Among them, the `type` field is used to describe the type of the Snippet, the `wait` field specifies whether to wait for this Snippet to finish executing before executing the next Snippet, and the `delay` field specifies how many milliseconds to wait before executing this Snippet. These fields are common fields for each Snippet.

The `data` field describes the execution of `ChangeLayoutMode`. The structure inside `data` is unique to each Snippet. When `data.mode` is `Normal`, it means setting the `LayoutMode` to the normal mode.

The usage of the remaining Snippets will be supplemented in the next chapter.

> [!TIP]
> When executing multiple Snippets simultaneously, the last Snippet should be set to wait (you can think of it as "simultaneous with the next action" in PPT), and the `wait` fields of the remaining Snippets should be set to `false`.
> 
> If you need to delay the execution, the values of the `delay` fields of these Snippets should be the same (the unit is ms).

## IV. Detailed Explanation of Snippet Parameters

In this chapter, you will learn the specific usage of all Snippet types in Chapter I. Unless otherwise specified, the parameters here refer to the `data` field in the Snippet.

### ChangeBackgroundImage | Modify the background image

| Parameter | Type | Remarks |
|---------|--------|----------------------|
| imageId | number | The `id` of the specified image in the `images` definition |

### ChangeLayoutMode | Modify the character presentation mode

| Parameter | Type | Remarks |
|------|-------------|----|
| mode | LayoutModes | - |

#### LayoutModes

| LayoutModes | Remarks |
|-------------|-------|
| Normal | Single or double characters |
| Three | Three characters |

### HideTalk | Hide the dialogue

Used to hide the dialogue box UI generated by Talk.

It should be noted that HideTalk has no `data` field.

### LayoutAppear | Present the character

Make the character appear and execute actions and expressions (if any).

| Parameter | Type | Remarks |
|-----------|-------------|----------------------|
| modelId | number | The `id` of the specified model in the `models` definition |
| from | PositionRel | The starting point of the movement |
| to | PositionRel | The ending point of the movement |
| motion | string | The physical action |
| facial | string | The facial action |
| moveSpeed | MoveSpeed | The movement speed |

#### PositionRel

| Parameter | Type | Remarks |
|--------|--------|----|
| side | Sides | The position |
| offset | number | The offset |

#### Sides

| Sides | Remarks |
|--------|----|
| Center | Centered |
| Left | Left |
| Right | Right |

#### MoveSpeed

| MoveSpeed | Remarks |
|--------------|------------|
| Slow | Slow (700ms) |
| Normal | Normal (500ms) |
| Fast | Fast (300ms) |
| Immediate | Immediate (0ms) |

### LayoutClear | Hide the character

Make the character disappear from the stage.

| Parameter | Type | Remarks |
|-----------|-------------|----------------------|
| modelId | number | The `id` of the specified model in the `models` definition |
| from | PositionRel | The starting point of the movement |
| to | PositionRel | The ending point of the movement |
| moveSpeed | MoveSpeed | The movement speed |

#### PositionRel

| Parameter | Type | Remarks |
|--------|--------|----|
| side | Sides | The position |
| offset | number | The offset |

#### Sides

| Sides | Remarks |
|--------|----|
| Center | Centered |
| Left | Left |
| Right | Right |

#### MoveSpeed

| MoveSpeed | Remarks |
|--------------|------------|
| Slow | Slow (700ms) |
| Normal | Normal (500ms) |
| Fast | Fast (300ms) |
| Immediate | Immediate (0ms) |

### Motion | Execute the character's action

Make the specified character on the stage execute an action.

| Parameter | Type | Remarks |
|---------|--------|----------------------|
| modelId | number | The `id` of the specified model in the `models` definition |
| motion | string | The physical action |
| facial | string | The facial action |

### Move | Move the character

Make the specified character on the stage move.

| Parameter | Type | Remarks |
|-----------|-------------|----------------------|
| modelId | number | The `id` of the specified model in the `models` definition |
| from | PositionRel | The starting point of the movement |
| to | PositionRel | The ending point of the movement |
| moveSpeed | MoveSpeed | The movement speed |

#### PositionRel

| Parameter | Type | Remarks |
|--------|--------|----|
| side | Sides | The position |
| offset | number | The offset |

#### Sides

| Sides | Remarks |
|--------|----|
| Center | Centered |
| Left | Left |
| Right | Right |

#### MoveSpeed

| MoveSpeed | Remarks |
|--------------|------------|
| Slow | Slow (700ms) |
| Normal | Normal (500ms) |
| Fast | Fast (300ms) |
| Immediate | Immediate (0ms) |

### Talk | Character dialogue

Show the dialogue box UI.

| Parameter | Type | Remarks |
|---------|--------|------|
| speaker | string | The speaker |
| content | string | The dialogue content |

### Telop | Announcement

| Parameter | Type | Remarks |
|---------|--------|------|
| content | string | The announcement content |

### BlackIn | Fade in from black

| Parameter | Type | Remarks |
|---------|--------|------|
| duration | number | Duration |

### BlackOut | Fade out to black

| Parameter | Type | Remarks |
|---------|--------|------|
| duration | number | Duration |