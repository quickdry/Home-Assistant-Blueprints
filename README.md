# Home-Assistant-Blueprints
Personal workspace for Home Assistant blueprints, automations, scripts, etc


Step 1: Install the Blueprint File

1. Open your Home Assistant configuration directory using the File Editor add-on, Studio Code Server, or Samba.
2. Navigate to /config/blueprints/automation/ (create a subfolder like smartsetup/ if you want to keep things tidy).
3. Upload or save smartsetup_ms0q_led_tap_relay-v2.yaml into that folder.
4. Go to Developer Tools > YAML and click Automations (or Reload All) so Home Assistant registers the new blueprint.

Step 2: Create Your input_boolean Helpers

Go to Settings > Devices & Services > Helpers > Create Helper > Toggle and create the following helpers:

Per Wall Plate / Gang (create for each active button):

• Tap Relay Helper (Required) — e.g., input_boolean.living_sw_g1_tap
Bridges physical taps into the Multi Click Button blueprint.
• Desired LED Helper (Required) — e.g., input_boolean.living_sw_g1_led
Controls whether that button's LED is ON or OFF.
• Desired Switch State Helper (Optional, needed for auto-sync) — e.g., input_boolean.living_sw_g1_state
Tracks whether the smart light/scene controlled by that button is ON or OFF.
• Auto-Sync Runtime Helper (Optional, needed for auto-sync) — e.g., input_boolean.living_sw_g1_sync
Turn ON to make the LED follow the Desired Switch State; turn OFF to keep the LED completely independent.

Whole-Home Helper (create once, optional):

• Global Auto-Sync Helper — e.g., input_boolean.all_switches_led_sync
Master toggle for all switches (turn OFF at night so LEDs stay off regardless of light states).

Step 3: Create the Relay & LED Automation (1 per Wall Switch)

1. Go to Settings > Automations & Scenes > Create Automation.
2. Select SmartSetup MS0Q (1–6 Gang) - Independent LED & Tap Relay.
3. Configure the inputs:
	• LED Restore Delay (ms): Set this 100–150 ms higher than the Time between clicks in your Multi Click Button blueprint (e.g., 650 ms if your Multi Click blueprint uses 500 ms).
	• Global Auto-Sync Helper: Select input_boolean.all_switches_led_sync (or leave blank).
	• Gangs 1–6: Map the physical switch.* entity and your newly created helpers for each gang on that wall plate. Leave any unused gangs blank.
4. Save the automation.

Step 4: Connect Your "Multi Click Button" Blueprint

For each gang on your switch, update (or create) its automation using AntonH's Multi Click Button blueprint:
• Button Entity: Select your Tap Relay Helper (input_boolean.living_sw_g1_tap)—never the physical switch.* entity.
• Single / Double / Triple Click Actions: Point these to toggle or set your Desired Switch State Helper (input_boolean.living_sw_g1_state) and control your smart lights/scenes.

Quick Verification Checklist

• Physical DIP Switches: Make sure the tiny DIP switches behind the MS0Q glass faceplate are set to Smart Bulb Mode (detached relay), otherwise turning the LED off via switch.turn_off will cut power to your smart bulbs.
• Testing Independent Mode: With Auto-Sync OFF, tap the wall button—your Multi Click action runs, and after ~0.65s the wall LED returns to match input_boolean.*_led.
• Testing Sync Mode: Turn ON both the Global Auto-Sync helper and a gang's Auto-Sync helper—the wall LED will immediately jump to match input_boolean.*_state and follow it whenever you tap.
If you'd like, I can:
Give you a Night Mode automation that turns off all_switches_led_sync and dims all switch LEDs at bedtimeShow you a companion blueprint to automatically bind Desired Switch State helpers to your actual light.* entities
