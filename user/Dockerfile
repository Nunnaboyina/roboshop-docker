#using existing nodejs image
FROM node:24.23.0
#Create /app directory 
WORKDIR /app
# Download the code to current directory
COPY package.json ./
COPY *.js ./
# install dependencies
RUN npm install
# Set ENV variable
ENV REDIS_URL="redis://redis:6379" \
    MONGO_URL="mongodb://mongodb:27017/users"
# Run the service
CMD ["node", "server.js"]