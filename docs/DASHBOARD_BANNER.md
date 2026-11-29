# Dashboard banner

The repository includes a custom SVG banner at `assets/dashboard-banner.svg`.

To display it in the Streamlit dashboard, add the following immediately after the dashboard caption in `app.py`:

```python
BANNER_PATH = PROJECT_ROOT / "assets" / "dashboard-banner.svg"
if BANNER_PATH.exists():
    st.image(str(BANNER_PATH), use_container_width=True)
```

The supplied source package also contains this integration in its updated `app.py`.
