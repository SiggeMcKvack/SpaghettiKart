# Android Critical Issues - Suggested Fixes

## FIX 1: Remove setupLatch Deadlock

### Current Code (BROKEN):
```java
// MainActivity.java
private static final CountDownLatch setupLatch = new CountDownLatch(1);

public static void waitForSetupFromNative() {
    try { setupLatch.await(); } catch (InterruptedException ignored) {}
}
```

### Solution: Remove the latch entirely
```java
// MainActivityy.java - REMOVE the setupLatch completely
// The native side is already using polling, so Java doesn't need to wait

// Engine.cpp already has proper polling:
while (!std::filesystem::exists(main_path) && poll_count < timeout_seconds * 10) {
    std::this_thread::sleep_for(std::chrono::milliseconds(100));
    poll_count++;
}
```

---

## FIX 2: Add Null Check to manualBackButton()

### Current Code (CRASHES):
```java
// SDLActivity.java (Line 636-637)
public static void manualBackButton() {
    mSingleton.pressBackButton();  // NPE if mSingleton is null
}
```

### Suggested Fix:
```java
// SDLActivity.java
public static void manualBackButton() {
    if (mSingleton != null) {
        mSingleton.pressBackButton();
    } else {
        Log.w(TAG, "manualBackButton called but mSingleton is null");
    }
}
```

---

## FIX 3: Fix mSurface Null Check

### Current Code (CRASHES):
```java
// SDLActivity.java (Line 706)
if (mSurface.mIsSurfaceReady && mHasFocus && mIsResumedCalled) {
    if (mSDLThread == null) {
        // ...
    }
}
```

### Suggested Fix:
```java
// SDLActivity.java
if (mSurface != null && mSurface.mIsSurfaceReady && mHasFocus && mIsResumedCalled) {
    if (mSDLThread == null) {
        // ...
    }
}
```

---

## FIX 4: Fix findChild() NPE

### Current Code (CRASHES):
```java
// MainActivity.java (Line 641-642)
private DocumentFile findChild(DocumentFile parent, String name) {
    for (DocumentFile f : parent.listFiles()) {  // NPE if listFiles() returns null
        if (name.equals(f.getName())) return f;
    }
    return null;
}
```

### Suggested Fix:
```java
// MainActivity.java
private DocumentFile findChild(DocumentFile parent, String name) {
    if (parent == null) {
        return null;
    }
    DocumentFile[] files = parent.listFiles();
    if (files == null) {
        return null;
    }
    for (DocumentFile f : files) {
        if (f == null || f.getName() == null) {
            continue;
        }
        if (name.equals(f.getName())) {
            return f;
        }
    }
    return null;
}
```

---

## FIX 5: Fix verifyWritable() Resource Leak

### Current Code (LEAKS):
```java
// MainActivity.java (Line 478-493)
private boolean verifyWritable(DocumentFile dir) {
    try {
        DocumentFile tmp = dir.createFile("application/octet-stream", ".saf_write_test");
        if (tmp == null) return false;
        OutputStream os = getContentResolver().openOutputStream(tmp.getUri(), "w");
        if (os == null) return false;
        os.write(1);
        os.flush();
        os.close();  // Not guaranteed if write() throws
        tmp.delete();
        return true;
    } catch (Exception e) {
        Log.w(TAG, "verifyWritable failed: " + e);
        return false;
    }
}
```

### Suggested Fix:
```java
// MainActivity.java
private boolean verifyWritable(DocumentFile dir) {
    try {
        DocumentFile tmp = dir.createFile("application/octet-stream", ".saf_write_test");
        if (tmp == null) return false;
        
        try (OutputStream os = getContentResolver().openOutputStream(tmp.getUri(), "w")) {
            if (os == null) return false;
            os.write(1);
            os.flush();
        }  // Automatically closed by try-with-resources
        
        tmp.delete();
        return true;
    } catch (Exception e) {
        Log.w(TAG, "verifyWritable failed: " + e);
        return false;
    }
}
```

---

## FIX 6: Migrate from onActivityResult to ActivityResultContract

### Current Code (DEPRECATED):
```java
// MainActivity.java (Line 410)
@Override
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
    super.onActivityResult(requestCode, resultCode, data);
    if (resultCode != RESULT_OK || data == null) return;

    if (requestCode == REQ_PICK_FOLDER) {
        handleFolderSelection(data.getData(), data.getFlags());
    } else if (requestCode == REQ_PICK_MK64) {
        handleRomFileSelection(data.getData());
    }
}
```

### Suggested Fix:
```java
// MainActivity.java - Add at class level
private ActivityResultLauncher<Intent> folderPickerLauncher = 
    registerForActivityResult(new ActivityResultContracts.OpenDocumentTree(), uri -> {
        if (uri != null) {
            handleFolderSelection(uri, Intent.FLAG_GRANT_READ_URI_PERMISSION | 
                                        Intent.FLAG_GRANT_WRITE_URI_PERMISSION);
        }
    });

private ActivityResultLauncher<Intent> romPickerLauncher = 
    registerForActivityResult(new ActivityResultContracts.OpenDocument(), uri -> {
        if (uri != null) {
            handleRomFileSelection(uri);
        }
    });

// Update the picker methods
public void openFolderPicker() {
    folderPickerLauncher.launch(new Intent(Intent.ACTION_OPEN_DOCUMENT_TREE));
}

public void openFilePickerForMk64() {
    romPickerLauncher.launch(new Intent(Intent.ACTION_OPEN_DOCUMENT));
}

// Remove onActivityResult entirely
```

---

## FIX 7: Fix getMainSharedObject() Null Check

### Current Code (CRASHES):
```java
// SDLActivity.java (Line 251)
protected String getMainSharedObject() {
    String library;
    String[] libraries = SDLActivity.mSingleton.getLibraries();
    if (libraries.length > 0) {
        library = "lib" + libraries[libraries.length - 1] + ".so";
    } else {
        library = "libmain.so";
    }
    return getContext().getApplicationInfo().nativeLibraryDir + "/" + library;
    // getApplicationInfo() could be null
}
```

### Suggested Fix:
```java
// SDLActivity.java
protected String getMainSharedObject() {
    String library;
    String[] libraries = SDLActivity.mSingleton.getLibraries();
    if (libraries.length > 0) {
        library = "lib" + libraries[libraries.length - 1] + ".so";
    } else {
        library = "libmain.so";
    }
    
    Context context = getContext();
    if (context == null || context.getApplicationInfo() == null) {
        Log.e(TAG, "Cannot get application info for native library");
        return "libmain.so";  // Return default
    }
    
    return context.getApplicationInfo().nativeLibraryDir + "/" + library;
}
```

---

## FIX 8: Fix Static Variable Thread Safety

### Current Code (RACE CONDITION):
```java
// SDLActivity.java
public static boolean mIsResumedCalled, mHasFocus;
public static NativeState mNextNativeState;
public static NativeState mCurrentNativeState;
```

### Suggested Fix:
```java
// SDLActivity.java - Mark as volatile for thread visibility
public static volatile boolean mIsResumedCalled;
public static volatile boolean mHasFocus;
public static volatile NativeState mNextNativeState;
public static volatile NativeState mCurrentNativeState;
```

---

## FIX 9: Remove System.exit(0) Calls

### Current Code (UNSAFE):
```java
// MainActivity.java
private void restartApp() {
    try {
        Intent i = getPackageManager().getLaunchIntentForPackage(getPackageName());
        if (i != null) {
            i.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP | Intent.FLAG_ACTIVITY_NEW_TASK);
            startActivity(i);
            finish();
            System.exit(0);  // DANGEROUS
        }
    } catch (Exception e) {
        Log.e(TAG, "restartApp", e);
        showToast("Please restart the app manually");
    }
}
```

### Suggested Fix:
```java
// MainActivity.java
private void restartApp() {
    try {
        Intent i = getPackageManager().getLaunchIntentForPackage(getPackageName());
        if (i != null) {
            i.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP | Intent.FLAG_ACTIVITY_NEW_TASK);
            startActivity(i);
            finish();
            // Remove System.exit(0) - let Android handle process termination
        }
    } catch (Exception e) {
        Log.e(TAG, "restartApp", e);
        showToast("Please restart the app manually");
    }
}
```

---

## FIX 10: Fix Handler Memory Leak

### Current Code (LEAKS):
```java
// MainActivity.java (Line 397)
new android.os.Handler(getMainLooper()).postDelayed(() -> {
    finish();
    System.exit(0);
}, 2000);  // If activity destroyed before 2000ms, leak occurs
```

### Suggested Fix:
```java
// MainActivity.java - Add Handler as class member
private Handler uiHandler;

@Override
protected void onCreate(Bundle savedInstanceState) {
    // ... existing code ...
    uiHandler = new Handler(getMainLooper());
}

private void openTorchDownload() {
    try {
        Intent browser = new Intent(Intent.ACTION_VIEW, 
            Uri.parse("https://github.com/izzy2lost/Torch/releases"));
        Intent chooser = Intent.createChooser(browser, 
            "Open Torch download page with:");
        chooser.setFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
        startActivity(chooser);
        showToast("Opening Torch download. App will close so you can install Torch.");
        
        // Close the app after a short delay
        uiHandler.postDelayed(this::finish, 2000);  // Don't call System.exit()
        
    } catch (Exception e) {
        Log.e(TAG, "openTorchDownload", e);
        showToast("Visit: https://github.com/izzy2lost/Torch/releases");
    }
}

@Override
protected void onDestroy() {
    // Remove any pending messages to prevent leaks
    if (uiHandler != null) {
        uiHandler.removeCallbacksAndMessages(null);
    }
    super.onDestroy();
}
```

---

## Summary of Changes

| Issue | File | Line | Severity | Status |
|-------|------|------|----------|--------|
| setupLatch deadlock | MainActivity.java | 50, 235 | CRITICAL | **Remove unused code** |
| manualBackButton NPE | SDLActivity.java | 637 | CRITICAL | **Add null check** |
| mSurface NPE | SDLActivity.java | 706 | CRITICAL | **Add null check** |
| findChild NPE | MainActivity.java | 641-642 | CRITICAL | **Add null checks** |
| verifyWritable leak | MainActivity.java | 478-493 | HIGH | **Use try-with-resources** |
| onActivityResult deprecated | MainActivity.java | 410 | MEDIUM | **Use ActivityResultContract** |
| getMainSharedObject NPE | SDLActivity.java | 251 | HIGH | **Add null check** |
| Static var race condition | SDLActivity.java | N/A | MEDIUM | **Add volatile keyword** |
| System.exit() usage | MainActivity.java | 352, 399 | MEDIUM | **Remove calls** |
| Handler memory leak | MainActivity.java | 397 | MEDIUM | **Remove delayed exit** |

