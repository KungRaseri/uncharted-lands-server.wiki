# World Generation System

## Overview

The world generation system creates procedurally generated game worlds using fractal noise algorithms. It generates realistic terrain with elevation, precipitation, and temperature layers, then determines biomes and resources for each tile and plot.

## Architecture

### Core Components

1. **world-generator.ts** - Noise-based terrain generation
2. **resource-generator.ts** - Resource calculation based on environmental factors
3. **world-creator.ts** - Complete world creation pipeline

### Data Flow

```
Client Request → Socket.IO Event Handler → World Creator
    ↓
Generate Noise Layers (elevation, precipitation, temperature)
    ↓
Chunk into Regions (10x10 tiles each)
    ↓
Determine Biomes for Each Tile
    ↓
Generate Plots with Resources
    ↓
Batch Insert to Database
    ↓
Return World ID + Stats
```

## API

### Socket.IO Event: `create-world`

**Request:**

```typescript
{
  worldName: string;          // Required: Name of the world
  serverId?: string | null;   // Optional: Server identifier
  seed?: number;              // Optional: Random seed (default: random)
  width?: number;             // Optional: World width (default: 100)
  height?: number;            // Optional: World height (default: 100)
}
```

**Response:**

```typescript
{
  success: boolean;
  worldId?: string;           // Generated world ID
  worldName?: string;         // Echo of world name
  stats?: {
    regionCount: number;      // Number of regions created
    tileCount: number;        // Number of tiles created
    plotCount: number;        // Number of plots created
    duration: number;         // Generation time in ms
  };
  error?: string;             // Error message if failed
  timestamp: number;
}
```

**Example Usage:**

```javascript
socket.emit(
  'create-world',
  {
    worldName: 'My New World',
    seed: 12345,
    width: 50,
    height: 50,
  },
  (response) => {
    if (response.success) {
      console.log(`World created: ${response.worldId}`);
      console.log('Stats:', response.stats);
    } else {
      console.error('Failed:', response.error);
    }
  }
);
```

## World Structure

### Hierarchy

- **World** - Top-level container
  - **Regions** - 10x10 chunks of tiles (for efficient loading)
    - **Tiles** - Individual map squares with biome and environment data
      - **Plots** - Subdivisions with specific resources

### Database Schema

**worlds:**

- `id` - Unique identifier
- `name` - World name
- `serverId` - Server association
- `elevationSettings` - Noise configuration for elevation
- `precipitationSettings` - Noise configuration for precipitation
- `temperatureSettings` - Noise configuration for temperature

**regions:**

- `id` - Unique identifier
- `worldId` - Parent world
- `name` - Region name (e.g., "Region 5,7")
- `xCoord`, `yCoord` - Region coordinates
- `elevationMap` - 10x10 elevation values (JSON)
- `precipitationMap` - 10x10 precipitation values (JSON)
- `temperatureMap` - 10x10 temperature values (JSON)

**tiles:**

- `id` - Unique identifier
- `regionId` - Parent region
- `biomeId` - Determined biome
- `type` - 'OCEAN' or 'LAND'
- `elevation` - Height value (-1 to 1)
- `precipitation` - Rainfall (mm/year)
- `temperature` - Average temp (°C)

**plots:**

- `id` - Unique identifier
- `tileId` - Parent tile
- `area` - Size in square units
- `solar` - Solar energy potential
- `wind` - Wind energy potential
- `food` - Food production capacity
- `water` - Water availability
- `wood` - Forest resources
- `stone` - Stone deposits
- `ore` - Ore deposits

## Noise Configuration

### Default Settings

**Elevation:**

```typescript
{
  amplitude: 1,
  persistence: 0.5,
  frequency: 1,
  octaves: 4,
  scale: (x) => x / 50  // Large features
}
```

**Precipitation:**

```typescript
{
  amplitude: 1,
  persistence: 0.5,
  frequency: 1,
  octaves: 3,
  scale: (x) => x / 60  // Medium-sized weather patterns
}
```

**Temperature:**

```typescript
{
  amplitude: 1,
  persistence: 0.4,
  frequency: 1,
  octaves: 3,
  scale: (x) => x / 80  // Broader climate zones
}
```

### Parameters Explained

- **amplitude**: Maximum height of noise (typically 1)
- **persistence**: How much each octave contributes (0.5 = halves each time)
- **frequency**: Base frequency (1 = normal)
- **octaves**: Number of noise layers to combine (more = more detail)
- **scale**: Function to scale coordinates (larger divisor = larger features)

## Biome Determination

Biomes are determined by precipitation and temperature:

1. Normalize precipitation to 0-450 mm/year range
2. Normalize temperature to -10°C to 32°C range
3. Query database for matching biome using `findBiome(precip, temp)`
4. Each biome has ranges for both parameters

**Example Biomes:**

- Desert: Low precipitation, high temperature
- Tundra: Low precipitation, low temperature
- Rainforest: High precipitation, high temperature
- Grassland: Medium precipitation, medium temperature

## Resource Generation

Resources are calculated based on environmental factors:

### Solar Energy

- Influenced by elevation (higher = more sun)
- Reduced by precipitation (clouds)
- Enhanced by temperature (warm = efficient)

### Wind Energy

- Stronger at higher elevations
- Enhanced by temperature differentials

### Food (Agriculture)

- Requires adequate precipitation
- Optimal temperature range (not too hot/cold)
- Requires solar energy
- Reduced in mountains

### Water

- Directly from precipitation
- Enhanced at lower elevations (collection)

### Wood (Forests)

- Requires precipitation
- Moderate temperatures
- Lower elevations preferred

### Stone (Quarries)

- Mountain regions (high elevation)
- Exposed rock formations

### Ore (Mining)

- Mountain regions only (elevation > 0.3)
- Concentrated in high peaks

## Performance Considerations

### Batching

World creation uses batched database inserts for efficiency:

- **Regions**: 100 per batch
- **Tiles**: 500 per batch
- **Plots**: 1000 per batch

### Generation Time

Typical generation times for a 100x100 world:

- Noise generation: ~500ms
- Biome determination: ~1-2s
- Resource calculation: ~2-3s
- Database insertion: ~1-2s
- **Total**: ~5-8 seconds

For a 50x50 world: ~2-3 seconds

### Memory Usage

- Small world (50x50): ~5-10 MB
- Medium world (100x100): ~20-30 MB
- Large world (200x200): ~80-120 MB

## Future Enhancements

- [ ] Customizable noise parameters via client
- [ ] Preview generation without database save
- [ ] Incremental region generation (load on demand)
- [ ] Rivers and lakes generation
- [ ] Special landmarks (mountains, valleys)
- [ ] Biome transition zones
- [ ] Climate simulation
- [ ] Seasonal variations

## Testing

To test world generation:

```javascript
// Small test world
socket.emit(
  'create-world',
  {
    worldName: 'Test World',
    seed: 42,
    width: 10,
    height: 10,
  },
  (response) => {
    console.log(response);
  }
);

// Performance test - medium world
socket.emit(
  'create-world',
  {
    worldName: 'Performance Test',
    width: 100,
    height: 100,
  },
  (response) => {
    console.log(`Generated in ${response.stats.duration}ms`);
  }
);
```

## Troubleshooting

### "No biomes found in database"

- Run database seeding: The biomes table must be populated first
- Check database connection

### Generation takes too long

- Reduce world size (try 50x50 instead of 100x100)
- Check database connection latency
- Verify batch sizes aren't too small

### Unrealistic terrain

- Adjust noise parameters (scale function controls feature size)
- Increase octaves for more detail (but slower generation)
- Adjust persistence for smoother/rougher terrain

## References

- [Perlin Noise Wikipedia](https://en.wikipedia.org/wiki/Perlin_noise)
- [Fractal Noise](https://en.wikipedia.org/wiki/Fractal_noise)
- [Procedural Generation](https://en.wikipedia.org/wiki/Procedural_generation)
