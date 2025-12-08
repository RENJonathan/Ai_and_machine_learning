# Setup Instructions for Performance Optimizations

This document provides step-by-step instructions to implement the performance optimizations recommended in the analysis.

## 1. Install Required Tools

### For Windows (PowerShell):

```powershell
# Install nbstripout
pip install nbstripout

# Optional: Install Git LFS (if you have large model files)
# Download from: https://git-lfs.github.com/
```

### Verify Installation:

```powershell
nbstripout --version
```

## 2. Configure nbstripout for This Repository

Run these commands in the repository root:

```powershell
# Install nbstripout for this repository
nbstripout --install

# This will automatically strip outputs from notebooks before committing
```

**What this does:**
- Adds a Git filter that automatically removes outputs from notebooks
- Prevents accidental commits of large embedded images
- Keeps your Git history clean and fast

## 3. Configure Git for Jupyter Notebooks

The `.gitattributes` file has been created. To enable the Jupyter notebook diff driver:

```powershell
# Configure git to use nbdiff for .ipynb files (optional, requires nbdime)
pip install nbdime
nbdime config-git --enable
```

## 4. Setup Git LFS (If You Have Large Files)

If you have model files (`.h5`, `.pkl`) or large datasets:

```powershell
# Initialize Git LFS
git lfs install

# The .gitattributes file already configures which files to track with LFS
```

## 5. Clean Existing Notebook

To clean the existing notebook:

```powershell
# Strip outputs from current notebook
jupyter nbconvert --clear-output --inplace Project.ipynb

# Or use nbstripout directly
nbstripout Project.ipynb
```

## 6. Best Practices Moving Forward

### Before Each Commit:

1. **Option A: Manual** (if nbstripout not installed)
   ```powershell
   jupyter nbconvert --clear-output --inplace Project.ipynb
   ```

2. **Option B: Automatic** (if nbstripout installed)
   - Just commit as normal, outputs will be stripped automatically

### During Development:

1. **Save plots to files instead of displaying:**
   ```python
   # Add to your notebook
   OUTPUT_DIR = Path('./outputs')
   OUTPUT_DIR.mkdir(exist_ok=True)
   
   # Instead of plt.show(), use:
   plt.savefig(OUTPUT_DIR / 'plot_name.png', dpi=150)
   plt.close()
   ```

2. **Use non-interactive matplotlib backend:**
   ```python
   import matplotlib
   matplotlib.use('Agg')  # Add at start of notebook
   ```

3. **Clear cell outputs after running:**
   - In Jupyter: `Cell > All Output > Clear`
   - Or clear specific cell: `Cell > Current Outputs > Clear`

## 7. Using the Optimized Notebook

The `Project_optimized.ipynb` has all outputs removed:

```powershell
# Rename/backup original
mv Project.ipynb Project_with_outputs.ipynb

# Use optimized version as main
cp Project_optimized.ipynb Project.ipynb

# Commit the clean version
git add Project.ipynb
git commit -m "feat: optimize notebook by removing embedded outputs"
```

## 8. Verify Optimizations

Check file sizes:

```powershell
# Original size
ls -lh Project_with_outputs.ipynb

# Optimized size
ls -lh Project.ipynb

# Should see ~93% reduction
```

## 9. Additional Performance Tips

### A. Data Loading Optimization

Replace `ImageDataGenerator` with `tf.data`:

```python
import tensorflow as tf

def create_dataset(image_paths, labels, batch_size=32):
    def load_image(path, label):
        img = tf.io.read_file(path)
        img = tf.image.decode_jpeg(img, channels=3)
        img = tf.image.resize(img, [150, 150])
        img = tf.cast(img, tf.float32) / 255.0
        return img, label
    
    dataset = tf.data.Dataset.from_tensor_slices((image_paths, labels))
    dataset = dataset.map(load_image, num_parallel_calls=tf.data.AUTOTUNE)
    dataset = dataset.cache()
    dataset = dataset.shuffle(1000)
    dataset = dataset.batch(batch_size)
    dataset = dataset.prefetch(tf.data.AUTOTUNE)
    return dataset
```

### B. Training Callbacks

Add callbacks for better training:

```python
from tensorflow.keras.callbacks import EarlyStopping, ModelCheckpoint, ReduceLROnPlateau

callbacks = [
    EarlyStopping(monitor='val_loss', patience=5, restore_best_weights=True),
    ModelCheckpoint('best_model.h5', save_best_only=True, monitor='val_accuracy'),
    ReduceLROnPlateau(monitor='val_loss', factor=0.5, patience=3)
]

model.fit(train_ds, validation_data=val_ds, epochs=50, callbacks=callbacks)
```

### C. Memory Management

```python
# Clear Keras session between runs
from tensorflow.keras import backend as K
K.clear_session()

# Close all matplotlib figures
import matplotlib.pyplot as plt
plt.close('all')

# Explicitly delete large objects
import gc
del large_object
gc.collect()
```

## 10. Troubleshooting

### nbstripout not working?

```powershell
# Check if installed
nbstripout --status

# Reinstall
nbstripout --uninstall
nbstripout --install
```

### Still seeing large commits?

```powershell
# Check what's being committed
git diff --cached --stat

# If notebooks still have outputs:
nbstripout Project.ipynb
git add Project.ipynb
```

### Want to keep some outputs?

Add a cell tag in Jupyter:
1. View > Cell Toolbar > Tags
2. Add tag "keep_output" to cells you want to preserve
3. Configure in `.nbstripout` file

## 11. Maintenance

### Weekly:
- Clear outputs: `Cell > All Output > Clear`
- Check file size: Should be < 500 KB

### Before Important Commits:
- Test notebook runs from top to bottom
- Verify no outputs are embedded
- Check file size

### Monthly:
- Review and optimize slow cells
- Update dependencies
- Check Git repository size

## Summary

✅ **What You Get:**
- 93.6% smaller notebook file
- 10-20x faster load times
- Clean Git history
- Faster Git operations
- Better collaboration (clean diffs)

🔄 **What to Do:**
1. Install nbstripout: `pip install nbstripout`
2. Configure: `nbstripout --install`
3. Use optimized notebook: `Project_optimized.ipynb`
4. Follow best practices above

📊 **Monitor:**
- File size stays < 500 KB
- Git commits are fast
- No embedded images in version control

For questions or issues, refer to:
- nbstripout docs: https://github.com/kynan/nbstripout
- Performance report: `PERFORMANCE_OPTIMIZATION_REPORT.md`
