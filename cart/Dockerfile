FROM node:24.23.0-alpine3.24 AS builder
WORKDIR /app
COPY package.json *.js ./
RUN npm install




FROM node:24.23.0-alpine3.24
EXPOSE 8080
WORKDIR /app
RUN addgroup -S roboshop && adduser -S roboshop -G roboshop && \
    chown -R roboshop:roboshop /app
COPY --from=builder /app /app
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
# # Run the service
# CMD ["node", "server.js"]