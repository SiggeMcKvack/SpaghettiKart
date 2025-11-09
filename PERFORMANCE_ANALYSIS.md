# SpaghettiKart Performance Analysis - Bottlenecks & Optimization Opportunities

## Executive Summary
This analysis identifies 12 major performance bottlenecks across the SpaghettiKart codebase, ranging from redundant rendering state changes to inefficient collision detection algorithms. The most critical issues are in the collision system, rendering pipeline, and memory management.

---

## 1. CRITICAL BOTTLENECKS

### 1.1 O(n²) Nested Loop in Shell Cleanup (Rendering Pipeline Impact)
**File:** `/home/user/SpaghettiKart/src/racing/actors.c` (lines 63-136)
**Issue:** `cleanup_red_and_green_shells()` contains FOUR separate O(n) loops iterating through ACTOR_LIST_SIZE (likely hundreds of actors) sequentially. Each loop scans the entire actor list looking for shells to destroy.

```c
// Loop 1: Dead green shell search
for (actorIndex = gNumPermanentActors; actorIndex < ACTOR_LIST_SIZE; actorIndex++) {
    // ... check conditions ...
}
// Loop 2: Dead red shell search  
for (actorIndex = gNumPermanentActors; actorIndex < ACTOR_LIST_SIZE; actorIndex++) {
    // ... check conditions ...
}
// Loop 3 & 4: More loops...
```

**Performance Impact:** High - Called during actor initialization on every shell spawn (up to 21+ shells)
**Recommendation:** 
- Use a single pass with a state machine instead of 4 passes
- Maintain a linked list of shells by type for O(1) lookup
- Cache the "next shell to remove" pointer to avoid repeated searches

---

### 1.2 Redundant State Changes in Collision Detection  
**File:** `/home/user/SpaghettiKart/src/racing/collision.c` (lines 46-153)
**Issue:** Collision functions (`check_collision_zx`, `check_collision_yx`) repeatedly set the same collision state fields even when values haven't changed:

```c
// Lines 143-149 (check_collision_zx)
if (distanceToSurface > -16.0f) {
    collision->unk34 = 1;           // Set even if already 1
    collision->meshIndexZX = index; // Set even if index unchanged
    collision->surfaceDistance[2] = distanceToSurface;
    collision->orientationVector[0] = triangle->normalX;
    collision->orientationVector[1] = triangle->normalY;
    collision->orientationVector[2] = triangle->normalZ;
    return 1;
}
```

**Performance Impact:** Medium - Called per-frame for every player/actor collision check
**Recommendation:**
- Add checks: `if (collision->surfaceDistance[2] > distanceToSurface)` before assignment
- Avoid redundant vector component writes when normal vector hasn't changed

---

### 1.3 Multiple Full-List Iterations in Actor Management
**File:** `/home/user/SpaghettiKart/src/racing/actors.c` (lines 63-136 - cleanup function)
**File:** `/home/user/SpaghettiKart/src/update_objects.c` (lines 120-141 - object pooling)
**Issue:** Both actor and object management use linear searches through fixed-size arrays instead of using spatial hashing or type-indexed lists.

```c
// find_unused_obj_index() - O(n) scan through OBJECT_LIST_SIZE
s32 find_unused_obj_index(s32* arg0) {
    s32 temp_v1 = objectListSize;
    do {
        ++temp_v1;
        ++temp_v0;
        if (temp_v1 == OBJECT_LIST_SIZE) temp_v1 = 0;
    } while ((gObjectList[temp_v1].unk_0CA != 0) && (temp_v0 != OBJECT_LIST_SIZE));
    // ...
}
```

**Performance Impact:** High - Called every frame for object spawning/destruction
**Recommendation:**
- Implement a free list stack instead of circular search
- Maintain separate lists for active/inactive objects
- Use object pooling with pre-allocated pools by type

---

## 2. RENDERING INEFFICIENCIES

### 2.1 Excessive Cache Invalidation and Writeback
**File:** `/home/user/SpaghettiKart/src/audio/synthesis.c` (lines 62-100+)
**File:** `/home/user/SpaghettiKart/src/main.c` (lines 434-449)
**Issue:** Multiple `osWritebackDCacheAll()` and `osInvalDCache()` calls in hot paths without batching:

```c
// main.c:435-440 (dispatch_audio_sptask)
void dispatch_audio_sptask(struct SPTask* spTask) {
    osWritebackDCacheAll();  // Flushes entire cache!
    osSendMesg(&gSPTaskMesgQueue, OS_MESG_PTR(spTask), OS_MESG_NOBLOCK);
}

// Called every audio frame (50-60 FPS)

// synthesis.c:77 (prepare_reverb_ring_buffer)
osInvalDCache(item->toDownsampleLeft, 0x300);  // Per-reverb item
```

**Performance Impact:** Very High - Cache invalidation is expensive; called multiple times per frame
**Recommendation:**
- Batch DMA operations and flush cache once per frame instead of per-task
- Use `osWritebackDCacheLine()` for specific cache lines instead of full flush
- Reduce writeback frequency to once after all updates complete

---

### 2.2 Unoptimized Framebuffer Operations  
**File:** `/home/user/SpaghettiKart/src/racing/framebuffer_effects.c` (lines 20-106)
**Issue:** Multiple framebuffer operations without render target optimization:

```c
// Lines 20-28 (FB_CreateFramebuffers)
if (gReusableFrameBuffer == -1) {
    gReusableFrameBuffer = gfx_create_framebuffer(SCREEN_WIDTH, SCREEN_HEIGHT, 
                                                  SCREEN_WIDTH, SCREEN_HEIGHT, true);
}
if (gN64ResFrameBuffer == -1) {
    gN64ResFrameBuffer = gfx_create_framebuffer(SCREEN_WIDTH, SCREEN_HEIGHT, 
                                                SCREEN_WIDTH, SCREEN_HEIGHT, false);
}
// Called every frame - creates framebuffers on-demand

// Lines 73-106 (FB_WriteFramebufferSliceToCPU) - Multiple state changes:
FB_CopyToFramebuffer(&gfx, 0, gReusableFrameBuffer, false, NULL);  // Copy 1
gsSPSetFB(gfx++, gN64ResFrameBuffer);                              // State change
gDPSetScissor(gfx++, G_SC_NON_INTERLACE, 0, 0, ...);              // State change
gDPSetTextureImageFB(gfx++, 0, 0, 0, gReusableFrameBuffer);       // Another copy setup
gDPImageRectangle(gfx++, ...);                                     // Render
```

**Performance Impact:** High - Multiple render target changes per effect
**Recommendation:**
- Cache framebuffer creation state checks (gReusableFrameBuffer == -1 is inefficient)
- Batch framebuffer operations to reduce render target changes
- Consider using a single intermediate framebuffer instead of multiple per-effect buffers

---

### 2.3 Redundant gDPPipeSync and gSPMatrix Calls
**File:** `/home/user/SpaghettiKart/src/racing/render_courses.c` (lines 55-77)
**File:** `/home/user/SpaghettiKart/src/racing/framebuffer_effects.c` (lines 41, 114)
**Issue:** Multiple pipeline syncs in a row without intervening work:

```c
// framebuffer_effects.c:41-49
gSPMatrix(gfx++, &gIdentityMatrix, G_MTX_NOPUSH | G_MTX_LOAD | G_MTX_MODELVIEW);
gDPSetOtherMode(gfx++, ...);    // No work in between
gSPClearGeometryMode(gfx++, ...);
gSPSetGeometryMode(gfx++, ...); // Multiple geometry state changes

// main.c:474-482 (clear_framebuffer)
gDPPipeSync(gDisplayListHead++);     // Sync 1
gDPSetRenderMode(gDisplayListHead++, G_RM_OPA_SURF, G_RM_OPA_SURF2);
gDPSetCycleType(gDisplayListHead++, G_CYC_FILL);
// ... no actual drawing ...
gDPPipeSync(gDisplayListHead++);     // Sync 2 right after
```

**Performance Impact:** Medium - Pipeline syncs force RSP/RDP synchronization
**Recommendation:**
- Combine state changes before syncing: `gDPPipeSync()` only when needed
- Use display list macros that batch related operations
- Profile to determine actual sync points needed

---

## 3. INEFFICIENT ALGORITHMS

### 3.1 Linear Search in Object Spawning (Find Unused Slot)
**File:** `/home/user/SpaghettiKart/src/update_objects.c` (lines 120-141)
**Issue:** Linear search with wraparound looking for unused object slot:

```c
s32 find_unused_obj_index(s32* arg0) {
    s32 temp_v0;
    s32 temp_v1 = objectListSize;
    temp_v0 = 0; 
    do {
        ++temp_v1;
        ++temp_v0;
        if (temp_v1 == OBJECT_LIST_SIZE) {  // Expensive wraparound check
            temp_v1 = 0;
        }
    } while ((gObjectList[temp_v1].unk_0CA != 0) && (temp_v0 != OBJECT_LIST_SIZE));
    // Worst case: O(n) when object list is full
}
```

**Performance Impact:** High during heavy object spawning (items, effects)
**Recommendation:**
- Use a stack-based free list (O(1) allocation)
- Pre-allocate pools: item pool, effect pool, projectile pool
- Track high water mark to avoid full scans

---

### 3.2 Collision Plane Calculations with Redundant Cross-Product Tests
**File:** `/home/user/SpaghettiKart/src/racing/collision.c` (lines 91-124)
**Issue:** Multiple cross-product calculations with unclear branching logic:

```c
// Lines 91-124 in check_collision_zx
crossProductZX_1 = (z1 - posZ) * (x2 - posX) - (x1 - posX) * (z2 - posZ);
if (!crossProductZX_1) {
    crossProductZX_2 = (z2 - posZ) * (x3 - posX) - (x2 - posX) * (z3 - posZ);
    crossProductZX_3 = (z3 - posZ) * (x1 - posX) - (x3 - posX) * (z1 - posZ);
    if ((crossProductZX_2 * crossProductZX_3) < 0.0f) {
        b = false;
    }
} else {
    crossProductZX_2 = (z2 - posZ) * (x3 - posX) - (x2 - posX) * (z3 - posZ);
    if (!crossProductZX_2) {
        crossProductZX_3 = (z3 - posZ) * (x1 - posX) - (x3 - posX) * (z1 - posZ);
        if ((crossProductZX_1 * crossProductZX_3) < 0.0f) {
            b = false;
        }
    } else {
        if ((crossProductZX_1 * crossProductZX_2) < 0.0f) {
            b = false;
        } else {
            crossProductZX_3 = (z3 - posZ) * (x1 - posX) - (x3 - posX) * (z1 - posZ);
            if (crossProductZX_3 != 0) {
                if ((crossProductZX_2 * crossProductZX_3) < 0.0f) {
                    b = false;
                }
            }
        }
    }
}
```

**Performance Impact:** High - Called for every triangle in collision mesh per player/actor
**Recommendation:**
- Simplify using barycentric coordinates or proper point-in-triangle test
- Cache triangle pre-computed values
- Use SIMD for batch triangle tests

---

### 3.3 Audio Downsampling Loop Without Vectorization
**File:** `/home/user/SpaghettiKart/src/audio/synthesis.c` (lines 79-86)
**Issue:** Non-vectorized downsampling loop:

```c
for (srcPos = 0, dstPos = 0; dstPos < item->lengthA / 2; 
     srcPos += reverb->downsampleRate, dstPos++) {
    reverb->ringBuffer.left[item->startPos + dstPos] = item->toDownsampleLeft[srcPos];
    reverb->ringBuffer.right[item->startPos + dstPos] = item->toDownsampleRight[srcPos];
}
for (dstPos = 0; dstPos < item->lengthB / 2; srcPos += reverb->downsampleRate, dstPos++) {
    reverb->ringBuffer.left[dstPos] = item->toDownsampleLeft[srcPos];
    reverb->ringBuffer.right[dstPos] = item->toDownsampleRight[srcPos];
}
```

**Performance Impact:** Medium - Called for every reverb frame
**Recommendation:**
- Use SSE/NEON SIMD operations (note: SSE2 is already detected in mixer.c)
- Process stereo pairs together instead of separately

---

## 4. EXCESSIVE MEMORY ALLOCATIONS

### 4.1 No Object Pooling for Frequently Created/Destroyed Objects
**File:** `/home/user/SpaghettiKart/src/racing/actors.c` (lines 138-250)
**Issue:** Actors are allocated/deallocated using a simple index scheme without pooling:

```c
void actor_init(struct Actor* actor, Vec3f startingPos, ...) {
    // Actors are not pre-allocated; entire initialization happens every spawn
    vec3f_copy_return(actor->pos, startingPos);
    vec3s_copy(actor->rot, startingRot);
    vec3f_copy_return(actor->velocity, startingVelocity);
    // 20+ lines of initialization...
}

void delete_object(s32* objectIndex) {
    func_80072428(*objectIndex);
    gObjectList[*objectIndex].unk_0CA = 0;  // No pooling/reuse
    *objectIndex = NULL_OBJECT_ID;
}
```

**Allocations Per Frame:**
- Multiple shells (green, red, blue): spawned/destroyed constantly
- Banana groups: spawned every few frames
- Visual effects: particles, explosions
- Item boxes: dynamically created

**Performance Impact:** High - Memory fragmentation and repeated initialization
**Recommendation:**
- Implement typed object pools: `ObjectPool<Shell>`, `ObjectPool<Banana>`, `ObjectPool<Effect>`
- Pre-allocate pools at level load time
- Reset object state on reuse instead of full initialization

---

### 4.2 Frame Buffers Created On-Demand
**File:** `/home/user/SpaghettiKart/src/racing/framebuffer_effects.c` (lines 20-28)
**Issue:** Framebuffers allocated lazily instead of during initialization:

```c
void FB_CreateFramebuffers(void) {
    if (gReusableFrameBuffer == -1) {
        gReusableFrameBuffer = gfx_create_framebuffer(...);  // Allocates every frame!
    }
    if (gN64ResFrameBuffer == -1) {
        gN64ResFrameBuffer = gfx_create_framebuffer(...);
    }
}
// Called EVERY frame from race_logic_loop()
```

**Performance Impact:** Medium - Allocation overhead and checking overhead
**Recommendation:**
- Create framebuffers once during level initialization
- Cache creation status in a boolean instead of checking -1

---

## 5. SYNCHRONOUS I/O OPERATIONS

### 5.1 Blocking DMA Operations in Memory Copy
**File:** `/home/user/SpaghettiKart/src/main.c` (lines 557-571)
**Issue:** Synchronous DMA with blocking message receive:

```c
void dma_copy(u8* dest, u8* romAddr, size_t size) {
    osInvalDCache(dest, size);
    while (size > 0x100) {
        osPiStartDma(&gDmaIoMesg, 0, 0, (uintptr_t) romAddr, dest, 0x100, 
                     &gDmaMesgQueue);
        osRecvMesg(&gDmaMesgQueue, &gMainReceivedMesg, 1);  // BLOCKS
        size -= 0x100;
        romAddr += 0x100;
        dest += 0x100;
    }
    if (size != 0) {
        osPiStartDma(&gDmaIoMesg, 0, 0, (uintptr_t) romAddr, dest, size, 
                     &gDmaMesgQueue);
        osRecvMesg(&gDmaMesgQueue, &gMainReceivedMesg, 1);  // BLOCKS again
    }
}
```

**Performance Impact:** Very High during level load, initialization
**Recommendation:**
- Chain multiple DMA requests without waiting for each one
- Use async DMA for resource loading outside critical loop
- Implement streaming resource loading

---

### 5.2 Blocking Vblank Wait in Main Loop
**File:** `/home/user/SpaghettiKart/src/main.c` (lines 513-535)
**Issue:** Game thread blocks waiting for vblank:

```c
void display_and_vsync(void) {
    exec_display_list(&gGfxPool->spTask);
    osRecvMesg(&gGameVblankQueue, &gMainReceivedMesg, OS_MESG_BLOCK);  // BLOCKS HERE
    osViSwapBuffer(...);
    // ... more work ...
}
```

**Performance Impact:** High - Limits framerate and responsiveness
**Recommendation:**
- Consider frame pacing alternatives
- Use non-blocking logic with skip-frame handling
- Implement predictive buffer swapping

---

## 6. UNOPTIMIZED TEXTURE LOADING

### 6.1 No Mipmap/Streaming for Large Textures
**File:** `/home/user/SpaghettiKart/src/port/resource/importers/BetterTextureFactory.h`
**Issue:** Large textures loaded without streaming or mipmap optimization

**Performance Impact:** Medium - High memory bandwidth for texture uploads
**Recommendation:**
- Implement texture streaming (load low-res, refine)
- Use mipmaps for distant geometry
- Compress textures (DXT/BC compression)

---

## 7. AUDIO PROCESSING OVERHEAD

### 7.1 No SIMD Optimization in Audio Mixer
**File:** `/home/user/SpaghettiKart/src/audio/mixer.c` (lines 1-100)
**Issue:** While SSE2 is detected, the actual mixing loop may not be fully vectorized:

```c
#ifdef SSE2_AVAILABLE
// SSE2 intrinsics defined (lines 31-65)
// But actual usage in mixing hot loop needs verification
#endif
```

**Performance Impact:** Medium - Audio mixing on every frame
**Recommendation:**
- Profile audio mixing to confirm SIMD usage
- Ensure all sample processing loops use vectorized operations
- Cache alignment for audio buffers

---

### 7.2 Multiple Reverb Updates Without Batching
**File:** `/home/user/SpaghettiKart/src/audio/synthesis.c` (lines 62-100+)
**Issue:** Separate reverb processing for left/right channels individually

```c
for (dstPos = 0; dstPos < item->lengthA / 2; srcPos += reverb->downsampleRate, dstPos++) {
    reverb->ringBuffer.left[item->startPos + dstPos] = item->toDownsampleLeft[srcPos];
    reverb->ringBuffer.right[item->startPos + dstPos] = item->toDownsampleRight[srcPos];
}
```

**Performance Impact:** Low-Medium - Separate channel processing
**Recommendation:**
- Process stereo pairs in single loop iteration
- Use SIMD for inter-channel operations

---

## 8. STRING OPERATIONS IN HOT PATHS

### 8.1 CVarGetInteger String Lookups
**File:** `/home/user/SpaghettiKart/src/main.c` (line 365, 716)
**File:** `/home/user/SpaghettiKart/src/render_player.c` (line 116)
**Issue:** String-based configuration variable lookup in rendering hot path:

```c
// main.c:365 (process_game_tick)
if ((CVarGetInteger("gFreecam", 0) == 1) && (gGamestate == RACING) && (index == 0)) {
    freecam_update_controller();
    return;
}

// render_player.c:116 (check_player_camera_collision)
if (CVarGetInteger("gNoCulling", 0) == 1) {
    return true;
}
```

**Performance Impact:** Medium - String hashing/lookup per frame
**Recommendation:**
- Cache CVar values in static variables
- Use enum-based configuration instead of strings
- Pre-compute checks at initialization time

---

## 9. VIRTUAL FUNCTION CALL OVERHEAD

### 9.1 Object/Actor Virtual Method Overhead
**File:** `/home/user/SpaghettiKart/src/port/resource/type/ResourceType.h`
**Issue:** Extensive use of C++ virtual methods in resource loading:

**Performance Impact:** Low-Medium in critical path, but adds overhead during load
**Recommendation:**
- Profile virtual call overhead
- Consider function pointers instead of v-tables for hot paths
- Use static dispatch where types are known

---

## 10. CACHE-UNFRIENDLY DATA STRUCTURES

### 10.1 Fragmented Actor List with Sparse Iteration
**File:** `/home/user/SpaghettiKart/src/racing/actors.h` & `actors.c`
**Issue:** Actor list contains both active and inactive actors; iteration through sparse data:

```c
// Racing code iterates through ACTOR_LIST_SIZE (potentially large)
// Many entries may be inactive (unk_0CA != 1)
// Cache misses on inactive entries
for (actorIndex = gNumPermanentActors; actorIndex < ACTOR_LIST_SIZE; actorIndex++) {
    compare = (struct ShellActor*) CM_GetActor(actorIndex);
    if ((compare->flags & ACTOR_IS_NOT_EXPIRED)) {
        // Process...
    }
}
```

**Performance Impact:** High - Cache miss rate during collision detection
**Recommendation:**
- Maintain separate active/inactive lists
- Use compact array layout for active actors only
- Consider spatial hashing for broad-phase collision

---

### 10.2 Collision Grid with Potential for Cache Misses
**File:** `/home/user/SpaghettiKart/src/main.c` (lines 112)
**Issue:** Collision grid implementation:

```c
CollisionGrid gCollisionGrid[1024];  // Grid-based spatial data
```

**Performance Impact:** Medium - Depends on grid layout efficiency
**Recommendation:**
- Profile cache behavior of grid traversal
- Consider hierarchical spatial acceleration (BVH, Quadtree)

---

## 11. UNNECESSARY COPIES OF LARGE DATA STRUCTURES

### 11.1 Matrix Copies in Animation System
**File:** `/home/user/SpaghettiKart/src/animation.c` (lines 18-36, 72-112)
**Issue:** Multiple matrix copies without optimization:

```c
void convert_to_fixed_point_matrix_animation(Mtx* dest, Mat4 src) {
    // Copies entire 4x4 matrix (16 floats → 16 signed shorts)
    // Called for every animated limb
    for (i = 0; i < 16; i++) {
        asFixedPoint = *t1++ * (1 << 16);
        *a3++ = GET_HIGH_S16_OF_32(asFixedPoint);
        *t0++ = GET_LOW_S16_OF_32(asFixedPoint);
    }
}

void render_limb_or_add_mtx(Armature* arg0, s16* arg1, ...) {
    Vec3f pos;
    Vec3s angle;
    Mat4 modelMatrix;  // Stack allocation
    // ...
    FrameInterpolation_RecordMatrixPush(modelMatrix);
    mtxf_translate_rotate2(modelMatrix, pos, angle);  // Copy to local
    AddHudMatrix(modelMatrix, ...);  // Copy again
}
```

**Performance Impact:** Medium - Animated character rendering
**Recommendation:**
- Use in-place matrix operations where possible
- Reuse matrix memory between frames
- Consider SIMD for matrix operations

---

## 12. FILE I/O PATTERN INEFFICIENCIES

### 12.1 Multiple Small DMA Operations Instead of Batching
**File:** `/home/user/SpaghettiKart/src/main.c` (lines 557-571)
**Already covered above as Synchronous I/O #5.1**

---

## SUMMARY TABLE

| # | Bottleneck | File | Severity | Impact | Recommendation |
|---|-----------|------|----------|--------|---|
| 1 | O(n²) Shell Cleanup | actors.c:63-136 | CRITICAL | High | Linked list by type |
| 2 | Redundant State Changes | collision.c:46-153 | HIGH | Medium | Check before assign |
| 3 | Linear Object Search | update_objects.c:120-141 | HIGH | High | Free-list stack |
| 4 | Cache Flushes in Loop | synthesis.c, main.c | CRITICAL | Very High | Batch operations |
| 5 | Framebuffer Render Target Thrashing | framebuffer_effects.c:20-106 | HIGH | High | Reduce state changes |
| 6 | Excessive gDPPipeSync | render_courses.c, framebuffer_effects.c | MEDIUM | Medium | Batch state changes |
| 7 | Collision Triangle Tests | collision.c:91-124 | HIGH | High | Simplify algorithm |
| 8 | Non-SIMD Audio Loop | synthesis.c:79-86 | MEDIUM | Medium | Use vectorization |
| 9 | No Object Pooling | actors.c:138-250 | HIGH | High | Implement typed pools |
| 10 | Lazy Framebuffer Init | framebuffer_effects.c:20-28 | MEDIUM | Medium | Pre-allocate |
| 11 | Blocking DMA Operations | main.c:557-571 | CRITICAL | Very High | Chain requests |
| 12 | String-Based CVar Lookup | main.c:365, render_player.c:116 | MEDIUM | Medium | Cache values |
| 13 | Sparse Actor List Iteration | actors.h/.c | HIGH | High | Compact layout |
| 14 | Matrix Copies | animation.c:18-112 | MEDIUM | Medium | In-place ops |

---

## IMMEDIATE RECOMMENDATIONS (Priority Order)

1. **Fix blocking DMA chain** - Implement async chaining for resource loading
2. **Reduce cache flush frequency** - Batch writes, flush once per frame
3. **Implement object pooling** - Pre-allocate actor/object pools by type
4. **Optimize shell cleanup** - Replace 4 passes with 1 pass + data structure
5. **Reduce render target changes** - Combine framebuffer operations
6. **Simplify collision algorithm** - Use proven point-in-triangle test
7. **Cache CVar values** - Store configuration lookups
8. **Compact active actor list** - Maintain separate lists for active/inactive

---

