<script>
    import maplibregl from "maplibre-gl";
    import PathFinder, { pathToGeoJSON } from "geojson-path-finder";
    import paths from "../data/PATH-paths.geo.json";
    import buildings from "../data/PATH-buildings.geo.json";

    import * as turf from "@turf/turf"; // this is for fitting the map boundary to GTA municipalities
    import { difference } from "@turf/difference";
    import positron from "../data/positron.json";
    import { onMount } from "svelte";
    import interest from "../data/PATH-Interest-Points.geo.json";
    import "maplibre-gl/dist/maplibre-gl.css";
    import Information from "./Information-button.svelte";
    import AdSense from './AdSense.svelte';

    import Input from "./Input.svelte";

    let menuOpen = $state(false);
    let map;
    let startend = $state("start");
    let header = $state(true);
    let placeholder = $state(
        "Type here or click on map to find a place in PATH",
    );
    let pathLineString;
    let start = createEmptyPoint();
    let finish = createEmptyPoint();
    let pathLocation = $state("Click to Find a Path");
    let accessiblePathLocation = $state("Barrier-Free Route Search: OFF");
    let startValue = $state("");
    let endValue = $state("");
    let accessibility = $state(false);
    let infoOpen = $state(false);
    let popupContainer = $state();
    let selectedBldgName = $state("");
    let link = $state();
    let colouring = [
        "match",
        ["get", "Level"],
        "Level B3",
        "#191970",
        "Level B2",
        "#2596be",
        "Level B1",
        "#72C3B8",
        "Level B0.5",
        "#6C7678",
        "Ground Level",
        "#00B6E6",
        "Level 1.5",
        "#0a9396",
        "Level 2",
        "#005f73",
        "Level 3",
        "#e09f3e",
        "Level 4",
        "#b08968",
        "Level 5",
        "#333d29",
        "Stairs",
        "#588157",
        "Escalators",
        "#F49200",
        "Ramp",
        "#C3B1E1",
        "Elevator",
        "#B4C424",
        "Bridge",
        "#7393B3",
        "Level 1 (Outside)",
        "#6699CD",
        "#a9d6e5",
    ];

    function createEmptyPoint() {
        return {
            type: "Feature",
            properties: {
                Id: 0,
                BldgName: "",
                Address: "",
            },
            geometry: {
                type: "Point",
                coordinates: [], // Fresh array every time!
            },
        };
    }
    function removePathString() {
        if (pathLineString != undefined) {
            pathLineString = undefined;
            map.removeLayer("routing-layer");
            map.removeSource("routing-source");
            map.removeLayer("routing-mask-layer");
            map.removeSource("routing-mask-source");
            map.removeLayer("routing-line-layer");
            map.removeSource("routing-line-source");
        }
        pathLineString = undefined;
    }

    function findpath(start, finish) {
        //remove source and layer if it already exists
        removePathString();

        //pathfinder function
        const pathFinder = new PathFinder(paths, {
            precision: 0.0000005,
            weight: function (a, b, props) {
                // Use the custom weight if it exists in your GeoJSON properties
                if (accessibility) {
                    if (
                        props.Level == "Elevator" ||
                        props.Level == "Escalator"
                    ) {
                        return props.AccessCost;
                    } else {
                        const dx = a[0] - b[0];
                        const dy = a[1] - b[1];
                        return Math.sqrt(dx * dx + dy * dy) * props.AccessCost;
                    }
                } else {
                    if (
                        props.Level == "Elevator" ||
                        props.Level == "Escalator"
                    ) {
                        return props.Cost;
                    } else {
                        const dx = a[0] - b[0];
                        const dy = a[1] - b[1];
                        return Math.sqrt(dx * dx + dy * dy) * props.Cost;
                    }
                }
            },
        });

        // 1. Calculate the raw path
        const calculatedPath = pathFinder.findPath(start, finish);

        // 2. CRITICAL SHIELD: If pathfinder returns undefined, exit gracefully instead of crashing
        if (!calculatedPath) {
            console.warn("No path could be found between these two points.");
            return;
        }

        // 3. Safe to parse now that we know it exists
        pathLineString = pathToGeoJSON(calculatedPath);

        let coordinates = pathLineString.geometry.coordinates;
        // Pass the first coordinates in the LineString to `lngLatBounds` &
        // wrap each coordinate pair in `extend` to include them in the bounds
        // result. A variation of this technique could be applied to zooming
        // to the bounds of multiple Points or Polygon geometries - it just
        // requires wrapping all the coordinates with the extend method.
        const bounds = coordinates.reduce(
            (bounds, coord) => {
                return bounds.extend(coord);
            },
            new maplibregl.LngLatBounds(coordinates[0], coordinates[0]),
        );

        map.fitBounds(bounds, {
            padding: {
                top: 200,
                left: 50,
                right: 50,
                bottom: 50,
            },
            bearing: map.getBearing(),
        });
        var bufferedmask = turf.buffer(pathLineString, 1000, {
            units: "meters",
        });
        var buffered = turf.buffer(pathLineString, 2, { units: "meters" });

        //cutout the mask
        const erasedResult = difference({
            type: "FeatureCollection",
            features: [bufferedmask, buffered],
        });

        //visualizing the information
        map.addSource("routing-mask-source", {
            type: "geojson",
            data: erasedResult,
        });

        map.addLayer({
            id: "routing-mask-layer",
            type: "fill",
            source: "routing-mask-source",
            paint: {
                "fill-opacity": 0.2,
                "fill-color": "black",
            },
        });

        //visualizing the information
        map.addSource("routing-source", {
            type: "geojson",
            data: buffered,
        });

        map.addLayer({
            id: "routing-layer",
            type: "line",
            source: "routing-source",
            paint: {
                "line-color": "yellow",
                "line-width": {
                    stops: [
                        [15, 1],
                        [18, 5],
                    ],
                },
            },
        });

        //visualizing the information
        map.addSource("routing-line-source", {
            type: "geojson",
            data: pathLineString,
        });

        map.addLayer({
            id: "routing-line-layer",
            type: "line",
            source: "routing-line-source",
            paint: {
                "line-color": "yellow",
                "line-width": {
                    stops: [
                        [15, 1],
                        [18, 1.5],
                    ],
                },
            },
        });
        map.moveLayer("poi-paths-building-labels");
        map.moveLayer("paths-building-layer");
        map.moveLayer("paths-exit-layer");
        map.moveLayer("path-interest-layer");
        map.moveLayer("paths-building-end");
        map.moveLayer("paths-building-start");
        map.moveLayer("paths-interest-layer-select");
    }

    const menuItems = [];

    for (const feature of buildings.features) {
        if (feature.properties.Type == "Building") {
            let bldgname;
            if (feature.properties.Address == "") {
                bldgname = feature.properties.BldgName;
            } else {
                bldgname = feature.properties.BldgName.concat(
                    " / (",
                    feature.properties.Address.split(",")[0],
                    ")",
                );
            }
            menuItems.push(bldgname);
        } else {
            let extname = feature.properties.BldgName.concat(
                " | Exit: ",
                feature.properties.ExitName,
            );

            menuItems.push(extname);
        }
        /*if (feature.properties.Address) menuItems.push(feature.properties.Address);*/
    }

    // Svelte 5 derived state: automatically updates when inputValue changes
    let filteredItemStart = $derived(
        startValue.trim() === ""
            ? []
            : menuItems.filter((item) =>
                  item.toLowerCase().includes(startValue.toLowerCase()),
              ),
    );
    let filteredItemFinish = $derived(
        endValue.trim() === ""
            ? []
            : menuItems.filter((item) =>
                  item.toLowerCase().includes(endValue.toLowerCase()),
              ),
    );

    function routePlanning(status, value, updatePoint) {
        let buildingname = value.split(/[|/]/)[0].trim();
        let exitname;

        // allow the distinction between the exits and normal buildings.
        if (value.split(/[|/]/)[1].includes(" Exit: ")) {
            exitname = value.split(/[|/]/)[1].replace(" Exit: ", "").trim();
        } else {
            exitname = "";
        }

        map.setFilter(`paths-building-${status}`, [
            "all",
            ["==", ["get", "BldgName"], buildingname],
            ["==", ["get", "ExitName"], exitname],
        ]);

        let buidingCoord = buildings.features.filter(
            (feature) =>
                feature.properties.BldgName === buildingname &&
                feature.properties.ExitName === exitname,
        );

        // update the coordinates of the finish point
        updatePoint.geometry.coordinates = buidingCoord[0].geometry.coordinates;
        map.flyTo({
            center: buidingCoord[0].geometry.coordinates,
            offset: [0, 200], // Adjust the offset as needed
            zoom: 18,
            speed: 0.8, // make the flying slow
            curve: 1, // change the speed at which it zooms out
        });
        //console.log(`${status} is ${updatePoint.geometry.coordinates}`);
    }

    function onclickePoints(
        status,
        point,
        e,
        buildingname,
        exitname,
        building,
    ) {
        startend = status;
        let searchbar;

        map.setFilter(`paths-building-${startend}`, [
            "all",
            ["==", ["get", "BldgName"], buildingname],
            ["==", ["get", "ExitName"], exitname],
        ]);
        //console.log(exitname)
        point.geometry.coordinates = building.geometry.coordinates;
        let address = e.features[0].properties.Address.split(",")[0];
        //console.log(e.features[0].properties.Type)
        map.flyTo({
            center: building.geometry.coordinates,
            offset: [0, 200], // Adjust the offset as needed
            zoom: 18,
            speed: 0.8, // make the flying slow
            curve: 1, // change the speed at which it zooms out
        });

        // return the value in searchbar, will display in search bar after clicking.

        if (e.features[0].properties.Type == "Exit") {
            searchbar = buildingname.concat(" | Exit ", exitname);
        } else if (e.features[0].properties.Type == "Building") {
            if (address != "") {
                searchbar = buildingname.concat(" / (", address, ")");
            } else {
                searchbar = buildingname;
            }
        }
        return searchbar;
    }

    onMount(() => {
        map = new maplibregl.Map({
            container: "map",
            style: positron, //'https://basemaps.cartocdn.com/gl/positron-gl-style/style.json',
            center: [-79.383, 43.648], // starting position
            minZoom: 12.5,
            zoom: 14.5,
            maxZoom: 22,
            projection: "globe",
            scrollZoom: true,
            attributionControl: false,
            bearing: -15.8,
        });
        // Instantiate and add Geolocate control
        // Add geolocate control to the map
        const geolocateControl = new maplibregl.GeolocateControl({
            positionOptions: {
                enableHighAccuracy: true,
            },
            trackUserLocation: true,
        });

        // Pass the position as the 2nd parameter (e.g., 'bottom-right', 'top-left', etc.)
        map.addControl(geolocateControl, "bottom-right");

        map.on("load", function () {
            map.addSource("paths-source", {
                type: "geojson",
                data: paths,
            });

            map.addSource("paths-building-source", {
                type: "geojson",
                data: buildings,
            });

            map.addSource("paths-interest-source", {
                type: "geojson",
                data: interest,
            });

            map.addLayer({
                id: "paths-layer",
                type: "line",
                source: "paths-source",
                filter: [
                    "match",
                    ["get", "Level"],
                    [
                        "Level B3",
                        "Level B2",
                        "Level B1",
                        "Level B0.5",
                        "Ground Level",
                        "Level 1.5",
                        "Level 2",
                        "Level 3",
                        "Level 4",
                        "Level 5",
                        "Bridge",
                        "Elevator",
                        "",
                    ],
                    true, // Return true if matched (keep the feature)
                    false,
                ],
                layout: {
                    "line-cap": "round",
                    "line-join": "round",
                },
                paint: {
                    "line-color": colouring,
                    "line-width": {
                        stops: [
                            [16, 3],
                            [18, 10],
                        ],
                    },
                },
            });

            map.addLayer({
                id: "paths-dashed-layer",
                type: "line",
                source: "paths-source",
                filter: [
                    "match",
                    ["get", "Level"],
                    ["Stairs", "Escalators", "Level 1 (Outside)", "Ramp"],
                    true, // Return true if matched (keep the feature)
                    false,
                ],
                layout: {
                    "line-join": "round",
                },
                paint: {
                    "line-color": colouring,
                    "line-width": {
                        stops: [
                            [15, 3],
                            [18, 6],
                        ],
                    },
                    "line-dasharray": [1, 0.75],
                },
            });

            map.addLayer({
                id: "poi-labels",
                type: "symbol",
                source: "paths-source",

                layout: {
                    "text-field": ["get", "Level"],
                    "text-font": ["Open Sans Bold"],
                    "text-offset": [0, 1],
                    "text-rotation-alignment": "map",

                    "text-justify": "auto",
                    "symbol-placement": "line",
                    "symbol-spacing": 200,
                    "text-size": 12,
                },
                minzoom: 15,
                paint: {
                    "text-halo-color": "white",
                    "text-halo-width": 2,
                    "text-color": "#484848",
                },
            });

            map.addLayer({
                id: "path-interest-layer",
                type: "circle",
                source: "paths-interest-source",
                paint: {
                    "circle-radius": {
                        stops: [
                            [14, 0],
                            [16, 3],
                            [18, 5],
                        ],
                    },
                    "circle-color": "white",
                    "circle-stroke-width": 2,
                    "circle-stroke-color": "#D93511",
                },
            });
            map.addLayer({
                id: "paths-interest-layer-select",
                type: "circle",
                source: "paths-interest-source",
                filter: ["==", ["get", "Link"], ""],
                paint: {
                    "circle-radius": {
                        stops: [
                            [14, 0],
                            [16, 3],
                            [18, 5],
                        ],
                    },
                    "circle-color": "#D9C743",
                    "circle-stroke-width": 2,
                    "circle-stroke-color": "#D93511",
                },
            });

            map.addLayer({
                id: "paths-exit-layer",
                type: "circle",
                source: "paths-building-source",
                filter: ["==", ["get", "Type"], "Exit"],
                paint: {
                    "circle-radius": {
                        stops: [
                            [14, 0],
                            [16, 3],
                            [18, 5],
                        ],
                    },
                    "circle-color": "white",
                    "circle-stroke-width": 2,
                    "circle-stroke-color": "#00B6E6",
                },
            });
            map.addLayer({
                id: "paths-building-layer",
                type: "circle",
                source: "paths-building-source",
                filter: ["==", ["get", "Type"], "Building"],
                paint: {
                    "circle-radius": 5,
                    "circle-color": "#e0e1dd",
                    "circle-stroke-width": 2,
                    "circle-stroke-color": "#000000",
                },
            });
            map.addLayer({
                id: "paths-building-start",
                type: "circle",
                source: "paths-building-source",
                filter: ["==", ["get", "BldgName"], ""],
                paint: {
                    "circle-radius": 5,
                    "circle-color": "#ff9f1c",
                    "circle-stroke-width": 2,
                    "circle-stroke-color": "#000000",
                },
            });

            map.addLayer({
                id: "paths-building-end",
                type: "circle",
                source: "paths-building-source",
                filter: ["==", ["get", "BldgName"], ""],
                paint: {
                    "circle-radius": 5,
                    "circle-color": "#AA4A44",
                    "circle-stroke-width": 2,
                    "circle-stroke-color": "#000000",
                },
            });

            map.addLayer({
                id: "poi-paths-building-labels",
                type: "symbol",
                source: "paths-building-source",
                minzoom: 16,
                filter: ["==", ["get", "Type"], "Building"],
                layout: {
                    "text-field": ["get", "BldgName"],
                    "text-font": ["Open Sans Bold", "Arial Unicode MS Bold"],
                    "text-anchor": "top",
                    "text-rotation-alignment": "viewport",
                    /*'text-radial-offset': 0.5,*/
                    "text-offset": [0, 0.5],
                    "text-justify": "center",
                    "text-max-width": 8,
                    "text-size": 12,
                },
                minZoom: 20,
                paint: {
                    "text-halo-color": "white",
                    "text-halo-width": 2,
                    "text-color": "#484848",
                },
            });
            map.addLayer({
                id: "poi-paths-exit-labels",
                type: "symbol",
                source: "paths-building-source",
                minzoom: 16,
                filter: ["==", ["get", "Type"], "Exit"],
                layout: {
                    "text-field": ["get", "ExitName"],
                    "text-font": ["Open Sans Bold", "Arial Unicode MS Bold"],
                    "text-anchor": "top",
                    "text-rotation-alignment": "viewport",
                    /*'text-radial-offset': 0.5,*/
                    "text-offset": [0, 0.5],
                    "text-justify": "center",
                    "text-max-width": 8,
                    "text-size": 12,
                },
                minZoom: 20,
                paint: {
                    "text-halo-color": "white",
                    "text-halo-width": 2,
                    "text-color": "#484848",
                },
            });
        });

        map.on(
            "click",
            ["paths-building-layer", "paths-exit-layer"],
            function (e) {
                let bldgName = e.features[0].properties.BldgName;
                let exitname;
                let originalBuilding;
                header = true
                // 1. Get the building name from the clicked feature
                if (e.features[0].properties.Type == "Exit") {
                    exitname = e.features[0].properties.ExitName;
                    originalBuilding = buildings.features.find(
                        (f) =>
                            f.properties.BldgName === bldgName &&
                            f.properties.ExitName == exitname,
                    );
                } else {
                    originalBuilding = buildings.features.find(
                        (f) => f.properties.BldgName === bldgName,
                    );
                    exitname = "";
                }

                if (menuOpen == true) {
                    endValue = onclickePoints(
                        "end",
                        finish,
                        e,
                        bldgName,
                        exitname,
                        originalBuilding,
                    );
                    filteredItemFinish = [];
                    // 3. Use unsimplified coordinates
                    findpath(start, finish);
                } else if (menuOpen == false) {
                    startValue = onclickePoints(
                        "start",
                        start,
                        e,
                        bldgName,
                        exitname,
                        originalBuilding,
                    );
                    filteredItemStart = [];
                    removePathString();
                }
                map.setFilter(`paths-interest-layer-select`, [
                    "all",
                    ["==", ["get", "Link"], ""],
                ]);

                const popup = new maplibregl.Popup({
                    closeButton: true,
                    closeOnClick: true,
                    maxWidth: '350px',
                    anchor: 'bottom',
                });

                bldgName = e.features[0].properties.BldgName;
                selectedBldgName = bldgName; // Update Svelte state
                link = e.features[0].properties.Link;

                // Existing routing logic...

                // Pass the actual DOM node to MapLibre
                popup
                    .setLngLat(e.lngLat)
                    .setDOMContent(popupContainer)
                    .addTo(map);
            },
        );

        map.on("click", ["path-interest-layer"], function (e) {
            header = false
            link = e.features[0].properties.Link;
            console.log("clicked", link);
            map.setFilter(`paths-interest-layer-select`, [
                "all",
                ["==", ["get", "Link"], link],
            ]);
            map.flyTo({
                center: e.features[0].geometry.coordinates,
                offset: [0, 200], // Adjust the offset as needed
                zoom: 18,
                speed: 0.8, // make the flying slow
                curve: 1, // change the speed at which it zooms out
            });

            const popup = new maplibregl.Popup({
                closeButton: true,
                closeOnClick: true,
                maxWidth: '350px',
                anchor: 'bottom',
                
            });


            popup.setLngLat(e.lngLat).setDOMContent(popupContainer).addTo(map);
        });

        map.on(
            "mouseenter",
            ["paths-building-layer", "paths-exit-layer", "path-interest-layer"],
            () => {
                map.getCanvas().style.cursor = "pointer";
            },
        );

        map.on(
            "mouseleave",
            ["paths-building-layer", "paths-exit-layer", "path-interest-layer"],
            () => {
                map.getCanvas().style.cursor = "";
            },
        );
    });
</script>

<main>
    <div id="map" class="map" />
</main>
<div class="ad-banner">
  <AdSense adSlot="YOUR_AD_SLOT_ID" adFormat="horizontal" fullWidthResponsive={false} />
</div>
<section class="routing-panel">
    <button
        class="app-button"
        onclick={() => {
            menuOpen = !menuOpen;

            if (menuOpen == true) {
                //if in path searching mode, change search bar name to destination
                placeholder = "Start";
                pathLocation = "Click to Find a Location";
            } else if (menuOpen == false) {
                // location finding mode
                // clear out the value in the search bar and remove the routing layers and selection on the starting building.
                removePathString();
                map.setFilter(`paths-building-end`, [
                    "all",
                    ["==", ["get", "BldgName"], ""],
                    ["==", ["get", "ExitName"], ""],
                ]);
                finish.geometry.coordinates = [];
                placeholder = "Click to Find a place in PATH";
                endValue = "";
                pathLocation = "Click to Find a Path";
            }
        }}
        style="background-color: {menuOpen
            ? '#283618'
            : '#F49200'}; color: {menuOpen ? 'white' : 'black'}"
        >{pathLocation}
    </button>

    <!-- Accessibility Function -->
    {#if menuOpen == true}
        <button
            class="app-button"
            onclick={() => {
                accessibility = !accessibility;
                if (accessibility == true) {
                    //if in path searching mode, change search bar name to destination
                    accessiblePathLocation = "Barrier-Free Route Search: ON";
                    findpath(start, finish);
                } else {
                    // location finding mode
                    // clear out the value in the search bar and remove the routing layers and selection on the starting building.
                    accessiblePathLocation = "Barrier-Free Route Search: OFF";
                    if (menuOpen) {
                        findpath(start, finish);
                    }
                }
            }}
            style="background-color: {accessibility
                ? '#F49200'
                : '#d9d9d9'}; color: {accessibility ? 'white' : 'black'}"
            >{accessiblePathLocation}
        </button>
    {/if}

    <div class="input-container">
        <Input bind:inputValue={startValue} {placeholder} />
        <!-- MENU -->
        {#if startValue.trim() !== "" && filteredItemStart.length > 0}
            <div class="dropdown-content">
                {#each filteredItemStart as item}
                    <div
                        role="button"
                        class="dropdown-item"
                        onclick={() => {
                            startValue = item;
                            console.log(item);
                            filteredItemStart = [];
                            routePlanning("start", startValue, start);
                            if (finish.geometry.coordinates.length != 0) {
                                findpath(start, finish);
                            }
                        }}
                        onkeydown={(e) =>
                            e.key === "Enter" && (startValue = item)}
                    >
                        <p>{item}</p>
                    </div>
                {/each}
            </div>
        {/if}
    </div>

    {#if menuOpen}
        <div class="input-container">
            <Input
                bind:inputValue={endValue}
                placeholder="Type or Click on map to find a destination"
            />
            <!-- MENU -->
            {#if endValue.trim() !== "" && filteredItemFinish.length > 0}
                <div class="dropdown-content">
                    {#each filteredItemFinish as item}
                        <div
                            role="button"
                            class="dropdown-item"
                            onclick={() => {
                                endValue = item;
                                filteredItemFinish = [];
                                // if it is in seaching path mode, run the find path and route planning functions, otherwise no need to run it.
                                routePlanning("end", endValue, finish);
                                if (menuOpen) {
                                    findpath(start, finish);
                                }
                            }}
                            onkeydown={(e) =>
                                e.key === "Enter" && (endValue = item)}
                        >
                            <p>{item}</p>
                        </div>
                    {/each}
                </div>
            {/if}
        </div>
    {/if}
</section>
<button
    class="info-button"
    onclick={() => {
        infoOpen = !infoOpen;
    }}
    style="background-color: {infoOpen ? 'white' : '#283618'}; color: {infoOpen
        ? 'black'
        : 'white'}"
    ><strong>i </strong>
</button>
{#if infoOpen}
    <div class="info-panel"><Information /></div>
{/if}

<!-- Hidden template container used by MapLibre Popup -->
<div style="display: none;">
    <div bind:this={popupContainer} class="popup-content">
        {#if header}
            <h3>{selectedBldgName}</h3>
        {/if}
        <div class="image-wrapper">
            <img src={link} alt={selectedBldgName} loading="lazy" />
        </div>
    </div>
</div>

<style>
    main {
        overflow-x: hidden;
    }
    .map {
        height: 100%;
        width: 100%;
        top: 0;
        left: 0%;
        position: absolute;
        overflow: hidden;
    }

    .routing-panel {
        position: absolute;
        width: 40vw;
        top: 2vh;
        left: 2vw;
        background-color: #588157;
        padding: 10px;
        z-index: 1; /* Ensures it sits above the map */
        display: flex;
        flex-direction: column;
        gap: 10px; /* Space between the two search bars */
        border-radius: 10px;
        max-width: calc(100vw - 4vw);
        box-sizing: border-box;
    }

    .dropdown-content {
        position: absolute;
        top: calc(100% + 4px);
        left: 10px;
        right: 10px;
        background-color: #f6f6f6;
        min-width: 230px;
        max-height: 200px;
        width: auto;
        border: 1px solid #f6f6f6;
        z-index: 1;
        font-family: Verdana;
        overflow-y: auto;
        border-radius: 5px;
        outline: 3px solid #f6bd60;
        box-sizing: border-box;

        z-index: 20;
    }
    .dropdown-item {
        cursor: pointer;
        min-width: 230px;
        box-sizing: border-box;
        padding-left: 15px;
        padding-right: 15px;
        border-radius: 20px;
    }

    /* Optional: Add a hover effect so users know it's clickable */
    .dropdown-item:hover {
        background-color: #e9e9e9;
    }

    .app-button {
        font-size: 12px;
        width: auto;
        height: 28px;
        border-radius: 20px;
        color: black;
        border-width: 0px;
        position: relative;
        font-weight: bold;
    }
    .info-button {
        left: 2vw;
        bottom: 10px;
        position: absolute;
        height: 30px;
        width: 30px;
        border-radius: 30px;
        background-color: #f49200;
        border-width: 0px;
        font-size: 18px;
        font-weight: bold;
    }
    .info-panel {
        left: 2vw;
        bottom: 45px;
        position: absolute;
        max-height: 40vh;
        max-width: 40vw;

        overflow-y: scroll;
        background-color: white;

        padding: 10px;
        border-radius: 15px;
    }

    /* Base popup container dimensions */
    .popup-content {
        /* Set a reasonable maximum footprint */
        width: auto;
        display: flex;
        flex-direction: column;
        gap: 6px;
    }

    .popup-content h3 {
        margin: 0;
        font-size: 15px;
        color: #222;
    }

    /* Image wrapper ensuring controlled dimensions */
    .image-wrapper {
        width: 100%;
        
        display: flex;
        justify-content: center;
        align-items: center;
        background-color: #f0f0f0; /* Fallback placeholder fill */
        border-radius: 8px;
        overflow: hidden;
    }

    .image-wrapper img {
        width: 100%;
        max-height: 300px;
       
        /* Fits the image nicely inside max-height/width without stretching or cropping */
        object-fit: contain;
        border-radius: 8px;
        display: block;
    }

    /* --- Tablets (600px and up) --- */
    @media screen and (max-width: 1100px) {
        .routing-panel {
            width: 100%;
            left: 2vw;
            right: 2vw;
            min-width: unset;
        }
    }

    /* SCROLL BARS */
    ::-webkit-scrollbar {
        width: 5px;
    } /* Track */
    ::-webkit-scrollbar-track {
        box-shadow: inset 0 0 5px grey;
        border-radius: 5px;
    }

    /* Handle */
    ::-webkit-scrollbar-thumb {
        background: #41729f;
        border-radius: 5px;
    }

    /* Handle on hover */
    ::-webkit-scrollbar-thumb:hover {
        background: #41729f;
    }
    /* In +page.svelte */
    .ad-banner {
    position: fixed;
    bottom: 12px;
    left: 50%;
    transform: translateX(-50%);
    z-index: 1000;
    width: 320px;
    height: 50px;
    display: block; /* Use block instead of flex */
    }

    @media (min-width: 768px) {
    .ad-banner {
        width: 728px;
        height: 90px;
    }
    }


</style>
