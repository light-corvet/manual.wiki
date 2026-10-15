# Linux Hard Info

## 1. dmidecode
```
# Install dmidecode
sudo apt update && sudo apt install dmidecode

# Show model info
sudo dmidecode | grep -A 9 "System Information"
```
## 2. Show sys info
```bash
cat /sys/class/dmi/id/product_name
```

## 3. inxi
```bash
sudo apt install inxi
inxi -M
```