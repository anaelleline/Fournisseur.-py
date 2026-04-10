# Fournisseur.-py
Le carnet d'adresses 
# fournisseur.py

class Fournisseur:
    def __init__(self, nom, telephone, adresse, medicaments, delai):
        self.nom = nom
        self.telephone = telephone
        self.adresse = adresse
        self.medicaments = medicaments  # liste
        self.delai = delai  # en jours

    def afficher(self):
        print("Nom :", self.nom)
        print("Téléphone :", self.telephone)
        print("Adresse :", self.adresse)
        print("Médicaments fournis :", ", ".join(self.medicaments))
        print("Délai de livraison :", self.delai, "jours")
        print("-" * 30)


# Liste des fournisseurs
liste_fournisseurs = []


# Ajouter un fournisseur
def ajouter_fournisseur():
    nom = input("Nom du fournisseur : ")
    telephone = input("Téléphone : ")
    adresse = input("Adresse : ")
    medicaments = input("Médicaments (séparés par des virgules) : ").split(",")
    delai = int(input("Délai de livraison (en jours) : "))

    f = Fournisseur(nom, telephone, adresse, medicaments, delai)
    liste_fournisseurs.append(f)
    print("Fournisseur ajouté avec succès.\n")


# Afficher tous les fournisseurs
def afficher_fournisseurs():
    if len(liste_fournisseurs) == 0:
        print("Aucun fournisseur enregistré.\n")
    else:
        for f in liste_fournisseurs:
            f.afficher()


# Rechercher un fournisseur
def rechercher_fournisseur(nom):
    for f in liste_fournisseurs:
        if f.nom.lower() == nom.lower():
            f.afficher()
            return
    print("Fournisseur non trouvé.\n")


# Menu simple
def menu():
    while True:
        print("\n=== Gestion des fournisseurs ===")
        print("1. Ajouter un fournisseur")
        print("2. Afficher tous les fournisseurs")
        print("3. Rechercher un fournisseur")
        print("4. Quitter")

        choix = input("Choix : ")

        if choix == "1":
            ajouter_fournisseur()
        elif choix == "2":
            afficher_fournisseurs()
        elif choix == "3":
            nom = input("Nom du fournisseur à rechercher : ")
            rechercher_fournisseur(nom)
        elif choix == "4":
            print("Fin du programme.")
            break
        else:
            print("Choix invalide.")


# Lancer le programme
if __name__ == "__main__":
    menu()
