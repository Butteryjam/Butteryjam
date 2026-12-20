![Vishaal S · @Butteryjam](./banner.svg)

## Featured project · Aurelia

![TypeScript](https://img.shields.io/badge/TypeScript-30254F?style=for-the-badge&logo=typescript&logoColor=75BDFF)
![Next.js](https://img.shields.io/badge/Next.js-30254F?style=for-the-badge&logo=nextdotjs&logoColor=FFFFFF)
![React Native](https://img.shields.io/badge/React_Native-30254F?style=for-the-badge&logo=react&logoColor=79E4FF)
![Expo](https://img.shields.io/badge/Expo-30254F?style=for-the-badge&logo=expo&logoColor=F9C1E8)
![Supabase](https://img.shields.io/badge/Supabase-30254F?style=for-the-badge&logo=supabase&logoColor=6CE3B3)

I built **Aurelia** so you can save a recipe from a photo, plan the week on your laptop, and cook from your phone.

- **Plan on the web.** The [shopping list](https://github.com/Butteryjam/aurelia/blob/main/src/lib/utils/shopping-consolidator.ts#L147-L218) adds up matching ingredients across recipes, keeps cups and grams separate, and links each item back to its recipes.
- **Cook on mobile.** Adjust servings to [scale ingredient quantities](https://github.com/Butteryjam/aurelia-mobile/blob/main/src/lib/quantity-scaler.ts). When a step says “simmer for 8–10 minutes,” the app [offers a 10-minute timer](https://github.com/Butteryjam/aurelia-mobile/blob/main/src/features/cook-mode/timer-utils.ts#L16-L37).

**[Open Aurelia ↗](https://aurelia-gamma-one.vercel.app/)** (sign-in required) · [Web source](https://github.com/Butteryjam/aurelia) · [Mobile source](https://github.com/Butteryjam/aurelia-mobile)

## Python projects

### [AniScope](https://github.com/Butteryjam/aniscope) · Anime discovery

![Python](https://img.shields.io/badge/Python-25294D?style=for-the-badge&logo=python&logoColor=FFD781)
![Streamlit](https://img.shields.io/badge/Streamlit-25294D?style=for-the-badge&logo=streamlit&logoColor=FF808F)
![Plotly](https://img.shields.io/badge/Plotly-25294D?style=for-the-badge&logo=plotly&logoColor=B3B4FF)
![AniList](https://img.shields.io/badge/AniList-25294D?style=for-the-badge&logo=anilist&logoColor=75BDFF)

AniScope recommends trending shows you haven’t saved yet and explains each pick. The [ranking algorithm](https://github.com/Butteryjam/aniscope/blob/main/services/recommendations.py#L18-L72) weights genre overlap with your watchlist at **70%** and community ratings at **30%**.

### [Waste Detection](https://github.com/Butteryjam/waste-detection) · Computer vision for waste sorting

![YOLOv8](https://img.shields.io/badge/YOLOv8-322549?style=for-the-badge&logo=yolo&logoColor=75E4E9)
![OpenCV](https://img.shields.io/badge/OpenCV-322549?style=for-the-badge&logo=opencv&logoColor=CDB4FF)
![Django](https://img.shields.io/badge/Django-322549?style=for-the-badge&logo=django&logoColor=83EAC0)
![Firebase](https://img.shields.io/badge/Firebase-322549?style=for-the-badge&logo=firebase&logoColor=FFBB77)

A YOLOv8 model classifies items in a webcam feed as biodegradable or non-biodegradable. The [Django app](https://github.com/Butteryjam/waste-detection/blob/main/DEPLOYMENT/PROJECT/APP/views.py#L74-L127) records the model’s confidence and bounding box, then sends a sorting command through Firebase.

## Open source · [Annapurna](https://github.com/ShashankS1011/Annapurna)

![Java](https://img.shields.io/badge/Java-40243F?style=for-the-badge&logo=openjdk&logoColor=FFB79D)
![Android](https://img.shields.io/badge/Android-40243F?style=for-the-badge&logo=android&logoColor=8CE7B5)
![SQLite](https://img.shields.io/badge/SQLite-40243F?style=for-the-badge&logo=sqlite&logoColor=7FD7FF)

I contributed **two merged pull requests** to this offline Android cookbook and wrote **seven unit tests** for them.

- **[Recipe counts by category · #91](https://github.com/ShashankS1011/Annapurna/pull/91)**  
  Each filter shows how many recipes match and updates as the collection changes.
- **[Grocery sorting · #92](https://github.com/ShashankS1011/Annapurna/pull/92)**  
  Switching to A–Z keeps purchased items checked and grouped separately.
