# Recommendation Feedback System

NuvioTV features a **local recommendation tuning engine** designed to personalize your **"Surprise Me"** and **"Recommended For You"** suggestions **without compromising your privacy**.

---

# How It Works

The system analyzes your **watch history** and **explicit feedback** to calculate a **relevance score** for movies and TV shows.

It **does not use complex machine learning models or external servers**. Instead, it relies on a **transparent genre-based weighting algorithm**.

---

# 1. User Actions

You can influence recommendations directly from the **content details screen**:

- 👍 **Like (Thumbs Up)**  
  Signals that you enjoy this specific content.

- 👎 **Dislike (Thumbs Down)**  
  Signals that you didn't enjoy this content.

- 🚫 **Not Interested (Dismiss)**  
  Hides a specific title from recommendations for a set period  
  (**7, 30, 90 days, or forever**).

---

# 2. The Algorithm

Every piece of content is assigned a **score based on its metadata**.  
Your feedback directly adjusts the **weight of the genres** associated with that content.

| Action | Effect on Genre Score |
|------|-----------------------|
| Watch History | Base score increased for frequently watched genres |
| Like | **+1.5** point bonus to all genres of the content |
| Dislike | **-0.5** point penalty to all genres of the content |
| Recency | **+2.0** point bonus if released in the last **2 years** |
| Rating | **IMDb rating** is added to the final score |

---

## Example

If you **Like** a **Sci-Fi / Action** movie:

1. The system identifies the genres: `["Sci-Fi", "Action"]`
2. Both **Sci-Fi** and **Action** receive a **permanent +1.5 boost** in your local profile.
3. Future recommendations will **prioritize items containing these genres**.

---

# 3. Privacy & Data Storage

- **Local Only**  
  All feedback data (**likes, dislikes, dismissals**) is stored locally on your device using **SharedPreferences**.

- **No Tracking**  
  No data is sent to **external servers, cloud storage, or third-party analytics**.

- **Offline Capable**  
  The recommendation engine works **entirely offline** once catalog data is cached.

---

# Features Powered by Feedback

- **Surprise Me**  
  Uses your **weighted genre profile** to randomly select a **high-scoring item you haven't watched yet**.

- **Recommended For You**  
  Displays a list of **top-scoring content tailored to your taste profile**.
