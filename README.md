# evilgpt
Ai 
{
  "format_version": "1.16.0",
  "minecraft:entity": {
    "description": {
      "identifier": "lethovesto:parasitic",
      "is_spawnable": true,
      "is_summonable": true,
      "is_experimental": false
    },
    "component_groups": {},
    "components": {
      "minecraft:experience_reward": {
        "on_death": "query.last_hit_by_player ? 3 : 0"
      },
      "minecraft:type_family": {
        "family": [
          "therizinosaurus",
          "parasitic"
        ]
      },
      "minecraft:breathable": {
        "total_supply": 15,
        "suffocate_time": -20,
        "breathes_air": true,
        "breathes_lava": true,
        "breathes_solids": false,
        "breathes_water": false,
        "generates_bubbles": true,
        "inhale_time": 0.0
      },
      "minecraft:navigation.walk": {
        "can_path_over_water": true,
        "avoid_water": true,
        "avoid_damage_blocks": true,
        "avoid_portals": false,
        "avoid_sun": false,
        "blocks_to_avoid": [],
        "can_breach": false,
        "can_break_doors": false,
        "can_jump": true,
        "can_open_doors": false,
        "can_open_iron_doors": false,
        "can_pass_doors": true,
        "can_path_from_air": false,
        "can_path_over_lava": false,
        "can_sink": true,
        "can_swim": false,
        "can_walk": true,
        "can_walk_in_lava": false,
        "is_amphibious": false
      },
      "minecraft:behavior.hurt_by_target": {
        "priority": 1,
        "alert_same_type": false,
        "hurt_owner": false
      },
      "minecraft:attack": {
        "damage": 15,
        "effect_duration": 0.0,
        "effect_name": "weakness"
      },
      "minecraft:behavior.melee_attack": {
        "priority": 3,
        "track_target": true,
        "attack_once": false,
        "can_spread_on_fire": false,
        "cooldown_time": 1.0,
        "inner_boundary_time_increase": 0.25,
        "max_path_time": 0.55,
        "melee_fov": 90.0,
        "min_path_time": 0.2,
        "outer_boundary_time_increase": 0.5,
        "path_fail_time_increase": 0.75,
        "path_inner_boundary": 16.0,
        "path_outer_boundary": 32.0,
        "random_stop_interval": 0,
        "reach_multiplier": 1.5,
        "require_complete_path": false,
        "speed_multiplier": 1.0,
        "x_max_rotation": 30.0,
        "y_max_head_rotation": 30.0
      },
      "minecraft:follow_range": {
        "value": 90,
        "max": 90
      },
      "minecraft:collision_box": {
        "height": 4.0,
        "width": 3.0
      },
      "minecraft:nameable": {
        "allow_name_tag_renaming": true,
        "always_show": false
      },
      "minecraft:health": {
        "value": 360,
        "max": 360
      },
      "minecraft:behavior.nearest_attackable_target": {
        "priority": 2,
        "must_see": true,
        "must_see_forget_duration": 40.0,
        "entity_types": [
          {
            "filters": {
              "any_of": [
                {
                  "test": "is_family",
                  "subject": "other",
                  "value": "player"
                }
              ]
            },
            "must_see": true,
            "max_dist": 30.0
          }
        ],
        "attack_owner": false,
        "must_reach": false,
        "persist_time": 0.0,
        "reselect_targets": false,
        "scan_interval": 10,
        "set_persistent": false,
        "target_invisible_multiplier": 0.7,
        "target_search_height": -1.0,
        "target_sneak_visibility_multiplier": 0.8,
        "within_radius": 0
      },
      "minecraft:movement.basic": {},
      "minecraft:jump.static": {
        "jump_power": 0.42
      },
      "minecraft:can_climb": {},
      "minecraft:hurt_on_condition": {
        "damage_conditions": [
          {
            "filters": {
              "test": "in_lava",
              "subject": "self",
              "operator": "==",
              "value": true
            },
            "cause": "lava",
            "damage_per_tick": 4
          }
        ]
      },
      "minecraft:movement": {
        "value": 0.38
      },
      "minecraft:despawn": {
        "despawn_from_distance": {}
      },
      "minecraft:behavior.float": {
        "priority": 0,
        "sink_with_passengers": false
      },
      "minecraft:behavior.random_stroll": {
        "priority": 6,
        "speed_multiplier": 0.8
      },
      "minecraft:behavior.look_at_player": {
        "priority": 7,
        "look_distance": 6,
        "probability": 0.02
      },
      "minecraft:behavior.random_look_around": {
        "priority": 9
      },
      "minecraft:leashable": {
        "soft_distance": 4,
        "hard_distance": 6,
        "max_distance": 10
      },
      "minecraft:balloonable": {
        "mass": 1.0,
        "max_distance": 10.0,
        "soft_distance": 2.0
      },
      "minecraft:physics": {
        "has_collision": true,
        "has_gravity": true,
        "push_towards_closest_space": false
      },
      "minecraft:pushable": {
        "is_pushable": true,
        "is_pushable_by_piston": true
      },
      "minecraft:conditional_bandwidth_optimization": {}
    },
    "events": {
      "on:death": {
        "queue_command": {
          "command": []
        }
      },
      "on:hurt": {
        "queue_command": {
          "command": []
        }
      },
      "on:hurt_by_player": {
        "queue_command": {
          "command": []
        }
      },
      "on:ignite": {
        "queue_command": {
          "command": []
        }
      },
      "on:target_acquired": {
        "queue_command": {
          "command": []
        }
      },
      "on:target_escape": {
        "queue_command": {
          "command": []
        }
      },
      "on:wake_with_owner": {
        "queue_command": {
          "command": []
        }
      }
    }
  }
}