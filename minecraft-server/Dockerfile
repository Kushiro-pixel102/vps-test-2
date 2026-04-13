FROM eclipse-temurin:21-jre

WORKDIR /server

RUN apt update && apt install curl -y

# download your exact Paper jar
RUN curl -L -o paper.jar "https://fill-data.papermc.io/v1/objects/25eb85bd8415195ce4bc188e1939e0c7cef77fb51d26d4e766407ee922561097/paper-1.21.11-130.jar"

# accept EULA automatically
RUN echo "eula=true" > eula.txt

EXPOSE 25565

CMD java -Xmx512M -Xms512M -jar paper.jar nogui