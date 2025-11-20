# Building Windows Installer from macOS

This guide explains how to build a Windows installer for KernEdge Studio from macOS (including Apple Silicon M2).

## Prerequisites

### Required Software

1. **Node.js** (version >=20.x <24)
   - Check your version: `node --version`
   - Install/update if needed: [Node.js Downloads](https://nodejs.org/)

2. **npm** (version >=10.x)
   - Check your version: `npm --version`

3. **Wine** (Optional but recommended for better compatibility)
   - Wine is needed for some Windows-specific build tools
   - Install via Homebrew:
     ```bash
     brew install --cask wine-stable
     ```
   - Or install via MacPorts if you prefer

4. **Git** (if not already installed)
   - Check: `git --version`
   - Install via Homebrew: `brew install git`

## Building for Windows

### Method 1: Using the npm script (Recommended)

The easiest way to build for Windows is using the provided npm script:

```bash
npm run package:win
```

This will:
1. Clean previous build artifacts
2. Build the main and renderer processes
3. Package the app for Windows
4. Create a Windows installer in `release/build/win-unpacked/` or `release/build/` directory

### Method 2: Using electron-builder directly

You can also build directly using electron-builder:

```bash
# First, build the application
npm run build

# Then package for Windows
npx electron-builder --win --x64
```

### Method 3: Build only (without packaging)

If you just want to build the application without creating an installer:

```bash
npm run build
```

This creates the production build in the `dist/` directory, but doesn't create the Windows installer.

## Build Output

After a successful build, you'll find:

- **Windows Installer**: `release/build/KernEdge Studio_4.0.6-beta.exe` (or similar)
- **Unpacked App**: `release/build/win-unpacked/` directory containing the full application

## Transferring to Windows Machine

### Option 1: Direct Transfer (Recommended)

1. **Copy the installer file**:
   - The `.exe` installer file can be transferred via:
     - USB drive
     - Network share
     - Cloud storage (Google Drive, Dropbox, etc.)
     - Email (if file size allows)

2. **On Windows machine**:
   - Double-click the `.exe` file to install
   - Follow the installation wizard

### Option 2: Transfer Unpacked Directory

If you prefer to test without installing:

1. **Copy the entire `win-unpacked` directory** to your Windows machine
2. **On Windows**, navigate to the directory and run:
   - `KernEdge Studio.exe` (or the executable name)

## Troubleshooting

### Issue: Build fails with native dependency errors

**Solution**: Native dependencies are pre-built and included in `resources/bin/win32/`. If you encounter issues:

1. Make sure all dependencies are installed:
   ```bash
   npm install
   ```

2. Rebuild native dependencies:
   ```bash
   npm run rebuild
   ```

### Issue: Wine-related errors

**Solution**: Wine is optional but can help with some Windows-specific tools. If you get Wine errors:

1. Install Wine (see Prerequisites)
2. Or try building without Wine - electron-builder can work without it for most cases

### Issue: "Cannot find module" errors

**Solution**: 
1. Clean and reinstall:
   ```bash
   rm -rf node_modules package-lock.json
   npm install
   ```

2. Rebuild DLL:
   ```bash
   npm run build:dll
   ```

### Issue: Build succeeds but app doesn't run on Windows

**Solution**: 
1. Check Windows Event Viewer for error details
2. Ensure you're using a 64-bit Windows machine (the build targets x64)
3. Check that all required Windows runtime libraries are installed (Visual C++ Redistributables)

### Issue: Code signing warnings

**Solution**: Code signing is optional for local testing. The build will complete but may show warnings. For production releases, you'll need:
- A valid code signing certificate
- Configuration in `electron-builder.json`

## Building for Different Windows Architectures

Currently, the build is configured for **x64 (64-bit)** Windows only. To build for other architectures, you would need to modify `electron-builder.json`:

```json
"win": {
  "target": {
    "target": "default",
    "arch": ["x64", "ia32"]  // Add ia32 for 32-bit support
  }
}
```

Note: Building for multiple architectures from Mac may require additional setup.

## Testing Locally on Mac (Limited)

While you can't run the Windows `.exe` directly on Mac, you can:

1. **Test the development version**:
   ```bash
   npm run start:dev
   ```
   This runs the Electron app in development mode on macOS, which helps catch most issues before building for Windows.

2. **Use a Windows VM**: 
   - Run Windows in a virtual machine (Parallels, VMware, VirtualBox)
   - Build and test within the VM

## CI/CD Alternative

If you frequently need Windows builds, consider setting up a CI/CD pipeline:

- **GitHub Actions**: Free for public repos, can build on Windows runners
- **GitLab CI**: Similar capabilities
- **AppVeyor**: Specialized for Windows builds

Example GitHub Actions workflow would use `windows-latest` runner and run:
```yaml
- name: Build Windows
  run: npm run package:win
```

## Additional Notes

- **Build Time**: First build may take 5-10 minutes. Subsequent builds are faster.
- **Disk Space**: Ensure you have at least 2-3 GB free space for the build process
- **Network**: Some dependencies may need to be downloaded during build
- **Version**: The version number comes from `package.json`. Update it before building if needed.

## Quick Reference

```bash
# Full build and package for Windows
npm run package:win

# Just build (no installer)
npm run build

# Development mode (test on Mac)
npm run start:dev

# Clean build artifacts
npm run clean  # (if available) or manually delete dist/ and release/ directories
```

