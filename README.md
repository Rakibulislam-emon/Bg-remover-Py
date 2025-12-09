# 🎨 Batch Background Removal Tool

AI-powered background removal for product photography. Optimized for CPU processing.

## 📋 What It Does

- Removes backgrounds from 100+ images automatically
- Uses AI to detect products/subjects intelligently
- Saves transparent PNG files
- Works completely offline (no API costs)

## 🖥️ System Requirements

- **CPU:** Any modern processor (works great on Ryzen 5 5600G)
- **RAM:** 2GB minimum (8GB recommended)
- **Storage:** ~226 MB for the tool + space for your images
- **OS:** Windows, macOS, or Linux

## 📦 Installation

### Step 1: Install Dependencies

Open Command Prompt or PowerShell in the `z:\python` folder and run:

```bash
pip install -r requirements.txt
```

**What this does:**

- Installs `rembg` (the AI background remover) - ~50 MB
- Installs `Pillow` (image processing) - ~10 MB
- Installs `tqdm` (progress bars) - ~5 MB

**First-time setup:** On first run, it will download a ~176 MB AI model. This is one-time only!

### Step 2: Verify Installation

Run this to check if everything installed correctly:

```bash
python background_remover.py
```

If you see the file selector window, you're ready! ✅

## 🚀 How to Use

### Basic Usage

1. **Open Command Prompt** in `z:\python` folder

   - Press `Windows + R`, type `cmd`, press Enter
   - Type: `cd z:\python` and press Enter

2. **Run the script:**

   ```bash
   python background_remover.py
   ```

3. **Select your images:**

   - A window will pop up
   - Navigate to your product photos
   - Hold `Ctrl` and click to select multiple images
   - Click "Open"

4. **Wait for processing:**

   - Progress bar shows current status
   - Typical speed: 3-6 seconds per image
   - 100 images = ~5-10 minutes

5. **Get your results:**
   - Processed images appear in `output_no_bg` folder
   - Folder opens automatically when done
   - Files are named: `original_name_no_bg.png`

### Example

```
Before: product_photo_001.jpg (with messy background)
After:  product_photo_001_no_bg.png (transparent background)
```

## ⚙️ Configuration

You can customize the tool by editing `config.py`:

### Change Output Folder

```python
OUTPUT_FOLDER = "my_custom_folder"  # Default: "output_no_bg"
```

### Use Different AI Model

```python
MODEL_NAME = "u2net"      # Best quality (default)
# MODEL_NAME = "u2netp"   # Faster but lower quality
# MODEL_NAME = "silueta"  # Optimized for people/portraits
```

### Enable High-Quality Edge Processing

```python
ALPHA_MATTING = True  # Better edges, but 2x slower
```

## 🎯 Supported Image Formats

**Input:** JPG, JPEG, PNG, WebP, BMP  
**Output:** PNG (with transparency)

## 📊 Performance Guide

### Your System (Ryzen 5 5600G, 8GB RAM)

| Images     | Processing Time | Output Size |
| ---------- | --------------- | ----------- |
| 10 images  | ~30-60 seconds  | ~20-50 MB   |
| 50 images  | ~2.5-5 minutes  | ~100-250 MB |
| 100 images | ~5-10 minutes   | ~200-500 MB |
| 500 images | ~25-50 minutes  | ~1-2.5 GB   |

**Memory usage:** ~1-1.5 GB RAM while processing

## ❗ Troubleshooting

### "No module named 'rembg'" error

**Solution:** Run `pip install -r requirements.txt` again

### "Out of memory" error

**Solution:** Close other programs while processing large batches

### Processing is very slow

**Causes:**

- First run downloads the AI model (~176 MB) - only happens once
- CPU is being used by other programs
- Very large images (try resizing to 2000x2000 max)

### File selector doesn't appear

**Solution:** Make sure you're not running multiple instances simultaneously

### Results have rough edges

**Solution:** In `config.py`, set `ALPHA_MATTING = True` for better quality

## 🔧 Advanced Tips

### Process Specific Image Types Only

Create a subfolder called `products` and only put the images you want to process there. Then modify line 90 in `background_remover.py` to point to that folder.

### Batch Process by Folders

To process multiple folders, run the script multiple times and select images from different folders.

### Check Which Model is Downloaded

The AI model is stored at:

```
C:\Users\YourUsername\.u2net\
```

You can delete this folder to force re-download if needed.

## 💡 Pro Tips

1. **Organize Before Processing:** Put all product photos in one folder for easy selection
2. **Keep Originals:** The tool never modifies your original files
3. **Test First:** Try with 5-10 images first to verify quality
4. **Rename Outputs:** Use batch rename tools if you want to remove the `_no_bg` suffix
5. **Quality Check:** Always visually inspect a few results before using them

## 📝 Example Workflow

```
1. Shoot 100 product photos
2. Transfer to PC: D:\Photos\Products\
3. Run: python background_remover.py
4. Select all 100 images
5. Wait ~8 minutes
6. Open output_no_bg folder
7. Use transparent images on website/marketplace
```

## ⚡ Quick Reference

```bash
# Install everything
pip install -r requirements.txt

# Run the tool
python background_remover.py

# Update the tool (if needed later)
pip install --upgrade rembg Pillow tqdm
```

## 🆘 Need Help?

**Common Issues:**

- Slow processing → Normal for CPU, expected 3-6 sec/image
- Large file sizes → PNG with transparency is larger than JPG
- Quality issues → Try `ALPHA_MATTING = True` in config.py

## 📄 License

This tool uses:

- `rembg` - MIT License
- `Pillow` - PIL License
- `tqdm` - MIT License

---

**Made for product photography batch processing on Ryzen 5 5600G 🚀**
# Bg-remover-Py
