import { Heart, MapPin, Mail, Users } from "lucide-react";

export const Footer = () => {
  return (
    <footer className="bg-primary text-primary-foreground py-12">
      <div className="container mx-auto px-4 sm:px-6 lg:px-8">
        <div className="grid grid-cols-1 md:grid-cols-3 gap-8">
          {/* Logo et description */}
          <div>
            <h3 className="text-xl font-bold mb-4 bg-gradient-primary bg-clip-text text-transparent">
              Lomita RP
            </h3>
            <p className="text-primary-foreground/80 text-sm leading-relaxed mb-4">
              Une ville de roleplay immersive où chaque histoire compte. 
              Rejoignez notre communauté et vivez des expériences uniques.
            </p>
            <div className="flex items-center gap-2 text-sm text-primary-foreground/60">
              <Heart className="h-4 w-4" />
              <span>Fait avec passion par la communauté Lomita</span>
            </div>
          </div>

          {/* Liens rapides */}
          <div>
            <h4 className="font-semibold mb-4">Liens rapides</h4>
            <ul className="space-y-2 text-sm">
              <li>
                <a href="#accueil" className="text-primary-foreground/80 hover:text-primary-foreground transition-colors">
                  Accueil
                </a>
              </li>
              <li>
                <a href="#apropos" className="text-primary-foreground/80 hover:text-primary-foreground transition-colors">
                  À propos
                </a>
              </li>
              <li>
                <a href="#informations" className="text-primary-foreground/80 hover:text-primary-foreground transition-colors">
                  Informations
                </a>
              </li>
              <li>
                <a href="#rejoindre" className="text-primary-foreground/80 hover:text-primary-foreground transition-colors">
                  Nous rejoindre
                </a>
              </li>
            </ul>
          </div>

          {/* Contact */}
          <div>
            <h4 className="font-semibold mb-4">Contact</h4>
            <div className="space-y-3 text-sm">
              <div className="flex items-center gap-2">
                <Mail className="h-4 w-4 text-primary-foreground/60" />
                <span className="text-primary-foreground/80">contact@lomitarp.com</span>
              </div>
              <div className="flex items-center gap-2">
                <Users className="h-4 w-4 text-primary-foreground/60" />
                <span className="text-primary-foreground/80">discord.gg/lomitarp</span>
              </div>
              <div className="flex items-center gap-2">
                <MapPin className="h-4 w-4 text-primary-foreground/60" />
                <span className="text-primary-foreground/80">Serveur Lomita RP</span>
              </div>
            </div>
          </div>
        </div>

        <div className="border-t border-primary-foreground/20 mt-8 pt-8">
          <div className="flex flex-col sm:flex-row justify-between items-center gap-4">
            <p className="text-primary-foreground/60 text-sm">
              © 2024 Lomita RP. Tous droits réservés.
            </p>
            <div className="flex gap-4 text-sm">
              <a href="#" className="text-primary-foreground/60 hover:text-primary-foreground transition-colors">
                Règlement
              </a>
              <a href="#" className="text-primary-foreground/60 hover:text-primary-foreground transition-colors">
                Politique de confidentialité
              </a>
            </div>
          </div>
        </div>
      </div>
    </footer>
  );
};
import { useState } from "react";
import { Button } from "@/components/ui/button";
import { Menu, X } from "lucide-react";

interface NavigationProps {
  activeSection: string;
  onSectionChange: (section: string) => void;
}

export const Navigation = ({ activeSection, onSectionChange }: NavigationProps) => {
  const [isMenuOpen, setIsMenuOpen] = useState(false);

  const navItems = [
    { id: "accueil", label: "Accueil" },
    { id: "apropos", label: "À propos" },
    { id: "informations", label: "Informations" },
    { id: "rejoindre", label: "Rejoindre" },
  ];

  const handleNavClick = (sectionId: string) => {
    onSectionChange(sectionId);
    setIsMenuOpen(false);
  };

  return (
    <nav className="fixed top-0 left-0 right-0 z-50 bg-background/80 backdrop-blur-lg border-b border-border">
      <div className="container mx-auto px-4 sm:px-6 lg:px-8">
        <div className="flex justify-between items-center h-16">
          {/* Logo */}
          <div 
            className="text-xl font-bold cursor-pointer bg-gradient-primary bg-clip-text text-transparent"
            onClick={() => handleNavClick("accueil")}
          >
            Lomita RP
          </div>

          {/* Desktop Navigation */}
          <div className="hidden md:flex space-x-8">
            {navItems.map((item) => (
              <button
                key={item.id}
                onClick={() => handleNavClick(item.id)}
                className={`text-sm font-medium transition-colors hover:text-accent ${
                  activeSection === item.id 
                    ? "text-accent" 
                    : "text-muted-foreground"
                }`}
              >
                {item.label}
              </button>
            ))}
          </div>

          {/* Mobile Menu Button */}
          <div className="md:hidden">
            <Button
              variant="ghost"
              size="sm"
              onClick={() => setIsMenuOpen(!isMenuOpen)}
            >
              {isMenuOpen ? <X size={20} /> : <Menu size={20} />}
            </Button>
          </div>
        </div>

        {/* Mobile Navigation */}
        {isMenuOpen && (
          <div className="md:hidden py-4 border-t border-border animate-fade-in">
            <div className="flex flex-col space-y-3">
              {navItems.map((item) => (
                <button
                  key={item.id}
                  onClick={() => handleNavClick(item.id)}
                  className={`text-left py-2 px-4 rounded-md text-sm font-medium transition-colors ${
                    activeSection === item.id
                      ? "bg-accent/10 text-accent"
                      : "text-muted-foreground hover:text-accent hover:bg-accent/5"
                  }`}
                >
                  {item.label}
                </button>
              ))}
            </div>
          </div>
        )}
      </div>
    </nav>
  );
};
import { Card } from "@/components/ui/card";
import { Heart, Globe, Users2, Zap } from "lucide-react";

export const AboutSection = () => {
  const features = [
    {
      icon: Heart,
      title: "Communauté bienveillante",
      description: "Une atmosphère chaleureuse où chaque joueur est respecté et peut s'épanouir."
    },
    {
      icon: Globe,
      title: "Monde immersif",
      description: "Un univers riche avec des quartiers uniques, des commerces et une économie réaliste."
    },
    {
      icon: Users2,
      title: "Roleplay authentique",
      description: "Des interactions réalistes avec un système de métiers et d'activités variées."
    },
    {
      icon: Zap,
      title: "Innovation continue",
      description: "Des mises à jour régulières et des nouveautés pour enrichir votre expérience."
    }
  ];

  return (
    <section id="apropos" className="py-20 bg-secondary/30">
      <div className="container mx-auto px-4 sm:px-6 lg:px-8">
        <div className="text-center mb-16 animate-fade-in">
          <h2 className="text-3xl sm:text-4xl lg:text-5xl font-bold mb-6">
            Découvrez{" "}
            <span className="bg-gradient-primary bg-clip-text text-transparent">
              Lomita RP
            </span>
          </h2>
          <p className="text-lg text-muted-foreground max-w-3xl mx-auto leading-relaxed">
            Lomita RP est bien plus qu'un simple serveur de jeu de rôle. 
            C'est une communauté vivante où chaque citoyen contribue à créer 
            des histoires mémorables dans un environnement immersif et respectueux.
          </p>
        </div>

        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mb-16">
          {features.map((feature, index) => (
            <Card 
              key={index} 
              className="p-6 text-center hover:shadow-elegant transition-all duration-300 hover:-translate-y-1 animate-slide-up"
              style={{ animationDelay: `${index * 0.1}s` }}
            >
              <div className="flex justify-center mb-4">
                <div className="p-3 bg-accent/10 rounded-full">
                  <feature.icon className="h-6 w-6 text-accent" />
                </div>
              </div>
              <h3 className="text-lg font-semibold mb-3">{feature.title}</h3>
              <p className="text-muted-foreground text-sm leading-relaxed">
                {feature.description}
              </p>
            </Card>
          ))}
        </div>

        <div className="bg-card rounded-2xl p-8 shadow-elegant animate-fade-in">
          <div className="grid grid-cols-1 lg:grid-cols-2 gap-8 items-center">
            <div>
              <h3 className="text-2xl font-bold mb-4">Notre vision</h3>
              <p className="text-muted-foreground leading-relaxed mb-4">
                Chez Lomita RP, nous croyons que le jeu de rôle est un art qui permet 
                de créer des liens authentiques entre les joueurs. Notre ville virtuelle 
                est conçue pour offrir un cadre réaliste où chacun peut développer son 
                personnage et vivre des aventures inoubliables.
              </p>
              <p className="text-muted-foreground leading-relaxed">
                Que vous soyez débutant ou expert en roleplay, notre équipe de modération 
                dévouée et notre communauté accueillante vous aideront à vous intégrer 
                et à profiter pleinement de l'expérience Lomita.
              </p>
            </div>
            
            <div className="bg-gradient-primary rounded-xl p-6 text-white">
              <h4 className="text-xl font-semibold mb-4">Pourquoi choisir Lomita ?</h4>
              <ul className="space-y-3">
                <li className="flex items-center">
                  <div className="w-2 h-2 bg-white rounded-full mr-3"></div>
                  Staff disponible et à l'écoute
                </li>
                <li className="flex items-center">
                  <div className="w-2 h-2 bg-white rounded-full mr-3"></div>
                  Événements réguliers et variés
                </li>
                <li className="flex items-center">
                  <div className="w-2 h-2 bg-white rounded-full mr-3"></div>
                  Système économique équilibré
                </li>
                <li className="flex items-center">
                  <div className="w-2 h-2 bg-white rounded-full mr-3"></div>
                  Ambiance conviviale et respectueuse
                </li>
              </ul>
            </div>
          </div>
        </div>
      </div>
    </section>
  );
};
import { Card } import { Card } from "@/components/ui/card";
import { Heart, Globe, Users2, Zap } from "lucide-react";

export const AboutSection = () => {
  const features = [
    {
      icon: Heart,
      title: "Communauté bienveillante",
      description: "Une atmosphère chaleureuse où chaque joueur est respecté et peut s'épanouir."
    },
    {
      icon: Globe,
      title: "Monde immersif",
      description: "Un univers riche avec des quartiers uniques, des commerces et une économie réaliste."
    },
    {
      icon: Users2,
      title: "Roleplay authentique",
      description: "Des interactions réalistes avec un système de métiers et d'activités variées."
    },
    {
      icon: Zap,
      title: "Innovation continue",
      description: "Des mises à jour régulières et des nouveautés pour enrichir votre expérience."
    }
  ];

  return (
    <section id="apropos" className="py-20 bg-secondary/30">
      <div className="container mx-auto px-4 sm:px-6 lg:px-8">
        <div className="text-center mb-16 animate-fade-in">
          <h2 className="text-3xl sm:text-4xl lg:text-5xl font-bold mb-6">
            Découvrez{" "}
            <span className="bg-gradient-primary bg-clip-text text-transparent">
              Lomita RP
            </span>
          </h2>
          <p className="text-lg text-muted-foreground max-w-3xl mx-auto leading-relaxed">
            Lomita RP est bien plus qu'un simple serveur de jeu de rôle. 
            C'est une communauté vivante où chaque citoyen contribue à créer 
            des histoires mémorables dans un environnement immersif et respectueux.
          </p>
        </div>

        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mb-16">
          {features.map((feature, index) => (
            <Card 
              key={index} 
              className="p-6 text-center hover:shadow-elegant transition-all duration-300 hover:-translate-y-1 animate-slide-up"
              style={{ animationDelay: `${index * 0.1}s` }}
            >
              <div className="flex justify-center mb-4">
                <div className="p-3 bg-accent/10 rounded-full">
                  <feature.icon className="h-6 w-6 text-accent" />
                </div>
              </div>
              <h3 className="text-lg font-semibold mb-3">{feature.title}</h3>
              <p className="text-muted-foreground text-sm leading-relaxed">
                {feature.description}
              </p>
            </Card>
          ))}
        </div>

        <div className="bg-card rounded-2xl p-8 shadow-elegant animate-fade-in">
          <div className="grid grid-cols-1 lg:grid-cols-2 gap-8 items-center">
            <div>
              <h3 className="text-2xl font-bold mb-4">Notre vision</h3>
              <p className="text-muted-foreground leading-relaxed mb-4">
                Chez Lomita RP, nous croyons que le jeu de rôle est un art qui permet 
                de créer des liens authentiques entre les joueurs. Notre ville virtuelle 
                est conçue pour offrir un cadre réaliste où chacun peut développer son 
                personnage et vivre des aventures inoubliables.
              </p>
              <p className="text-muted-foreground leading-relaxed">
                Que vous soyez débutant ou expert en roleplay, notre équipe de modération 
                dévouée et notre communauté accueillante vous aideront à vous intégrer 
                et à profiter pleinement de l'expérience Lomita.
              </p>
            </div>
            
            <div className="bg-gradient-primary rounded-xl p-6 text-white">
              <h4 className="text-xl font-semibold mb-4">Pourquoi choisir Lomita ?</h4>
              <ul className="space-y-3">
                <li className="flex items-center">
                  <div className="w-2 h-2 bg-white rounded-full mr-3"></div>
                  Staff disponible et à l'écoute
                </li>
                <li className="flex items-center">
                  <div className="w-2 h-2 bg-white rounded-full mr-3"></div>
                  Événements réguliers et variés
                </li>
                <li className="flex items-center">
                  <div className="w-2 h-2 bg-white rounded-full mr-3"></div>
                  Système économique équilibré
                </li>
                <li className="flex items-center">
                  <div className="w-2 h-2 bg-white rounded-full mr-3"></div>
                  Ambiance conviviale et respectueuse
                </li>
              </ul>
            </div>
          </div>
        </div>
      </div>
    </section>
  );
