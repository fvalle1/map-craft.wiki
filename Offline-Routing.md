[MapCraft field guide](https://github.com/fvalle1/map-craft/wiki/Home) / Offline routing

# Plan a route offline

## Open the map

Choose **Maps → Base map**. In the linked Mac preview, the menu is called **Layers**. Click a map name to keep your current view. If it says **Not here**, choose **Go to map** to jump to the area it covers.

Missing a map? Choose **Add map folder…** and point MapCraft to the folder containing your `.gmap` bundles. Reopen the menu to refresh the list. Locked maps and NT products are unsupported.

## Choose where the paths come from

Open **File → Plan route…**. A visible trail on the map needs routing data before the planner can follow it.

| What you have | What to choose |
| --- | --- |
| A selected `.gmap` with routable lines | MapCraft uses it automatically unless a separate graph is loaded. Choose **Use selected .gmap instead** to switch back. |
| A local OpenStreetMap extract | Choose the `.osm.pbf` file and select **Build graph**. This turns the paths in the extract into a network the planner can follow. |
| A graph you built earlier | Select the file and choose **Open graph**. |
| Only your stops | Choose **Direct** for a straight-line sketch. |

For `.gmap` routes, MapCraft infers trail grades from labels and lacks access and one-way information. Check those details separately.

## Shape the trip

Choose an activity such as **Hiking** or **Cycling (touring)**. Pick two waypoints for **Start** and **Destination** or enter coordinates. Choose **Preview route**, then drag the line through a place you want to visit.

![A hiking route with two stops, ready to reshape on the map.](https://raw.githubusercontent.com/fvalle1/map-craft/43d9a03620f925994bccf4ac3727466b17a6780d/apps/mapcraft/tests/snapshots/map-route.png)

If a leg fails, move the stop closer to a connected path. **Keep straight** accepts a straight segment across the gap. Press **Enter** to save once the route looks right.

[Check the climb and send a GPX →](https://github.com/fvalle1/map-craft/wiki/Tracks-and-GPS)
