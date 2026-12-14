FROM mcr.microsoft.com/dotnet/sdk:10.0-noble@sha256:90e7fd8e883c907d946b623372587fbca8c4f89e10823881f38409610c907fde

RUN apt-get update \
    && apt-get install -y --no-install-recommends ffmpeg curl git ca-certificates \
    && rm -rf /var/lib/apt/lists/*

# Install LibMan CLI & EF Core tools
RUN dotnet tool install --global Microsoft.Web.LibraryManager.Cli \
    && dotnet tool install --global dotnet-ef
ENV PATH="$PATH:/root/.dotnet/tools"
