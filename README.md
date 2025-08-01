# 🕵️ Coniston Crime Mapping & Spatial Analysis | ArcGIS Pro

This project simulates a real-world police investigation using GIS to analyze a series of robberies and shootings in the town of Coniston, Ontario. ArcGIS Pro was used to visualize the event sequence, define search areas, and identify strategic locations for marine unit investigation.

---

## 📍 Project Overview

A series of six convenience store robberies occurred in under 40 minutes. Two ended in shootings—one fatal. GIS tools were used to:

- Map robbery locations
- Buffer high-risk zones for police ground search
- Determine the robbery sequence based on time
- Identify bridge locations for a possible weapon dump
- Create a PDF map layout for law enforcement visualization

---

## 🛠 Tools & Techniques

| Tool/Feature        | Purpose                                         |
|---------------------|-------------------------------------------------|
| ArcGIS Pro          | Desktop GIS platform for spatial analysis       |
| Buffer (250 m)      | Define police ground search area                |
| Intersect (Point)   | Identify river-road bridge intersections        |
| Attribute Table     | Sort robberies by time to determine sequence    |
| Map Layout (PDF)    | Present final findings to stakeholders          |

---

## 📂 Folder Structure

```
Coniston-Crime-Mapping-ArcGIS/
│
├── Data/
│   ├── Store_Buffers.shp and related files
│   ├── River_Road_Intersect.shp and related files
│
├── Screenshots/
│   ├── buffer_map.png
│   ├── robbery_order_table.png
│   ├── bridge_popup_caruso.png
│   ├── bridge_popup_government.png
│
├── MapLayout_Coniston_Crime.pdf
├── Robbery_Sequence.txt
├── Investigated_Bridges.txt
├── README.md
```

---

## 🔍 Key Outputs

### 🔸 Robbery Sequence (by Time / FID)

```
1. FID 4 – 9:10 AM
2. FID 1 – 9:18 AM
3. FID 3 – 9:27 AM
4. FID 5 – 9:34 AM
5. FID 0 – 9:39 AM (Shooting)
6. FID 2 – 9:47 AM (Fatal Shooting)
```

### 🔸 Investigated Bridges (Weapon Dump Candidates)

1. **Caruso Street Bridge**
   - OBJECTID: 5782

2. **Government Road Bridge**
   - OBJECTID: 3193

---

## 📸 Project Snapshots

![Buffer Map](screenshots/buffer_map.png)
*Buffered zones (250 m) around robbery sites.*

![Robbery Table](screenshots/robbery_order_table.png)
*Sorted robbery sequence based on Time attribute.*

![Bridge Popup](screenshots/bridge_popup_government.png)
*Intersect point near suspected bridge dump site.*

---

## 🚀 Lessons & Applications

- GIS plays a crucial role in **crime mapping and incident response**.
- **Spatial analysis** helps narrow down search zones and plan resources.
- Interactive maps and layouts improve communication with law enforcement.

---

## 🙋‍♂️ Author

**Lakshay Girdher**  
GIS Enthusiast | ArcGIS Pro | Spatial Data Analyst  
📍 Based in Canada | 🌐 www.linkedin.com/in/
lakshay-girdher-a837602b7


---

## 📝 License

This project is shared under the MIT License. Free to use for educational and professional demonstrations.
