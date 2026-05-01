# Lightweight nginx image
FROM nginx:alpine

# Remove default files
RUN rm -rf /usr/share/nginx/html/*

# Copy only required files (keeps image small)
COPY index.html /usr/share/nginx/html/
COPY admin.html /usr/share/nginx/html/
COPY 404.html /usr/share/nginx/html/
COPY css /usr/share/nginx/html/css

# Expose port
EXPOSE 80

# Start nginx
CMD ["nginx", "-g", "daemon off;"]