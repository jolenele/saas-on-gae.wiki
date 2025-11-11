I set multer 5 MB limit for now. For larger images it can be increased or stream uploads to Cloud Storage and pass a signed GCS URI to Vision to avoid memory pressure.

memoryStorage() is convenient for small images; but in production I may have to upload to Google Cloud Storage and call Vision on the GCS URI.

Vision API calls are billable, so I only tested with small number of images.

Overall, it's fully working.