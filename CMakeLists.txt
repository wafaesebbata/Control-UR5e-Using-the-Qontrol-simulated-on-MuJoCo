cmake_minimum_required(VERSION 3.10)
project(pyqontrol CXX)

find_package(pinocchio REQUIRED)

enable_testing()

# Cible d'installation vide requise par cmeel
install(CODE "message(STATUS \"Installation factice pour pyqontrol\")")
