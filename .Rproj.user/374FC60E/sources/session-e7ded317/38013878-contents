library(tidyverse)
library(sf)
library(urbnmapr)

# Load county boundaries
sf <- get_urbn_map("counties", sf = TRUE)



contiguous_states <- sf |> 
  filter(state_name != "Alaska" &
         state_name != "Hawaii" &
         state_name != "Puerto Rico")

# Plot contiguous United States
par(mar = c(0, 0, 0, 0))

plot(
  st_geometry(contiguous_states),
  col = "#f2f2f2",
  bg = "skyblue",
  lwd = 0.25,
  border = 0
)



# Get town coordinates
library(tidygeocoder)

towns <- data.frame(
  town = c("Vestal", "Buffalo", "Shanghai", "Taipei"),
  region = c("New York", "New York", "Shanghai", "Taipei"),
  country = c("USA", "USA", "China", "Taiwan")
)

towns <- towns |>
  mutate(
    address = paste(town, region, country, sep = ", ")
  )


coordinates <- towns |>
  geocode(
    address = address,
    method = "osm"
  )

coordinates


###


# For China/Taiwan

library(pak)
library(rnaturalearth)
library(rnaturalearthhires)

# US county boundaries
us_map <- get_urbn_map("counties", sf = TRUE) |>
  filter(
    !state_name %in% c("Alaska", "Hawaii", "Puerto Rico")
  )

# World country boundaries
international_states <- ne_download(
  scale = 50,
  type = "states",
  category = "cultural",
  returnclass = "sf"
)

# Select China and Taiwan
international_states <- international_states |>
  filter(admin %in% c("China", "Taiwan"))
