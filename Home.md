```shell
#!/bin/bash

# === Configuration ===
DOMAIN="fonteynethekitchen.local"
AD_USER="AD_Join"
DC_IP="192.168.10.4" # IP du contrôleur de domaine (DC)

# === Vérification droits root ===
if [ "$EUID" -ne 0 ]; then
  echo "Ce script doit être lancé en tant que root (sudo)."
  exit 1
fi

echo "➡️  Installation des paquets requis..."
apt update && apt install -y realmd sssd adcli packagekit krb5-user

echo "➡️  Configuration DNS temporaire vers le contrôleur de domaine ($DC_IP)..."
echo "nameserver $DC_IP" > /etc/resolv.conf

echo "➡️  Synchronisation de l'heure (obligatoire pour Kerberos)..."
timedatectl set-ntp true

echo "➡️  Vérification du domaine..."
realm discover "$DOMAIN"
if [ $? -ne 0 ]; then
  echo "❌ Domaine introuvable. Vérifie que le DNS est correct et que le DC est accessible."
  exit 1
fi

echo "➡️  Saisie du mot de passe pour $AD_USER@$DOMAIN"
read -s -p "Mot de passe : " PASSWORD
echo

echo "➡️  Tentative de jointure au domaine..."
echo "$PASSWORD" | realm join -U "$AD_USER" "$DOMAIN" --install=/

if [ $? -ne 0 ]; then
  echo "❌ Échec de la jointure au domaine."
  exit 1
fi

echo "✅ Machine jointe avec succès au domaine $DOMAIN"

echo "➡️  Vérification..."
realm list
echo
id "$AD_USER@$DOMAIN"

echo "➡️  Vérification du service sssd..."
systemctl is-active --quiet sssd
if [ $? -ne 0 ]; then
  echo "❌ Le service sssd ne tourne pas. Démarrage en cours..."
  systemctl start sssd
  systemctl enable sssd
else
  echo "✅ Le service sssd fonctionne."
fi

echo "➡️  Activation de pam_mkhomedir pour créer automatiquement les home directories..."
if ! grep -q "pam_mkhomedir.so" /etc/pam.d/common-session; then
  echo "session required pam_mkhomedir.so skel=/etc/skel umask=0022" >> /etc/pam.d/common-session
  echo "✅ Ligne ajoutée à /etc/pam.d/common-session"
else
  echo "ℹ️ pam_mkhomedir est déjà activé."
fi

echo "➡️  Redémarrage de sssd pour prise en compte des modifications..."
systemctl restart sssd
echo "✅ Fin du script. Un redémarrage peut être nécessaire."
```
