FROM node:24.23.0-alpine3.24 As builder
WORKDIR /app
COPY package.json ./
COPY *.js ./
RUN npm install



FROM node:24.23.0-alpine3.24
WORKDIR /app
RUN addgroup -S roboshop && adduser -S roboshop -G roboshop
RUN chown -R roboshop:roboshop /app
COPY --from=builder /app /app
EXPOSE 8080 
USER roboshop
CMD ["node", "server.js"]




# #using existing nodejs image
# FROM node:24.23.0
# # exposing catalogue port
# EXPOSE 8080
# #Create /app directory 
# WORKDIR /app
# # Download the code to current directory
# COPY package.json ./
# COPY *.js ./
# #Install dependencies
# RUN npm install
# # Set ENV variable
# ENV MONGO_URL="mongodb://mongodb:27017/catalogue"
# # Run the service
# CMD ["node", "server.js"]