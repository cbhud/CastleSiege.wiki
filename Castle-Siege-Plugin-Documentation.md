# Homepage

## Installation

{% stepper %}
{% step %}

### Download and install

1. Download the plugin and its dependencies.
2. Put the `.jar` files into your server `plugins/` folder.
3. If the plugin includes an `arena.zip`, extract it into your **main server folder**.
4. Start/Restart your server.
   {% endstep %}
   {% endstepper %}

***

## Setup Guide

{% hint style="info" %}
If you find this tutorial confusing, please watch the video tutorial: <https://youtu.be/vcgLJUzd73k>
{% endhint %}

{% stepper %}
{% step %}

### Set the main lobby

Run:

* `/setlobby`

You need **OP** or the **cs.admin** permission.
{% endstep %}

{% step %}

### Import the arena world

1. Import the world (example world name: `arena`):
   * `/mv import arena normal`
2. Teleport to the world to verify it loaded:
   * `/mv tp arena`
     {% endstep %}

{% step %}

### Create a new arena

* Create the arena:
  * `/arena create <arenaname>`
* Example:
  * `/arena create arena1`
* Set the arena waiting lobby (while inside the arena world):
  * `/arena setlobby`
    {% endstep %}

{% step %}

### Set player spawns

Set the spawns for each role:

* `/arena setking`
* `/arena setdefenders`
* `/arena setattackers`
  {% endstep %}

{% step %}

### Select regeneration area

1. Get the WorldEdit wand:
   * `//wand`
2. Select positions:
   * Left click = first position
   * Right click = second position
3. Copy selection:
   * `//copy`
     {% endstep %}

{% step %}

### Finish the arena setup

* `/arena finish`
  {% endstep %}

{% step %}

### Extra settings (optional)

You can change more settings in these files:

* `arenas.yml`
* `config.yml`
* `scoreboards.yml`
* `messages.yml`
  {% endstep %}
  {% endstepper %}

***

{% hint style="success" %}
:star::star::star::star::star:

If everything works fine, feel free to leave a nice comment with a **5 star rating**.\
If you found any bugs or errors, please **don’t leave a bad review,** just message me on discord cbhud.
{% endhint %}