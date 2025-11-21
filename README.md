# Xinux Plymouth Boot Theme
![image](https://github.com/SergioRibera/s4rchiso-plymouth-theme/assets/56278796/0c6fc706-9131-4a94-bac9-ce4c8a7cd7a1)

Animated plymouth theme with Xinux logo and elegant look.

### Flake Install

Include in your `flake.nix` inputs:

```nix
inputs.mac-style-plymouth = {
  url = "github:xinux-org/xinux-plymouth-theme";
  inputs.nixpkgs.follows = "nixpkgs";
};
```

Apply the overlay (`mac-style-plymouth.overlays.default`) to nixpkgs, and enable plymouth as follows.

```nix
# in example
pkgs = import nixpkgs {
  overlays = [ inputs.mac-style-plymouth.overlays.default ];
};
```

Use Theme 🥳

```nix
boot = {
  plymouth = {
    enable = true;
    theme = "mac-style";
    themePackages = [ pkgs.mac-style-plymouth ];
  };
};
```

## Legacy Install

Configurate plymouth

```nix
{ pkgs, ... }: let
    mac-style-src = pkgs.fetchFromGitHub {
      owner = "xinux-org";
      repo = "xinux-plymouth-theme";
      rev = "";
      sha256 = "";
    };
    mac-style-load = pkgs.callPackage mac-style-src {};
in {
  boot = {
    plymouth = {
      enable = true;
      theme = "mac-style";
      themePackages = [ mac-style-load ];
    };
  };
}
```

## Acknowledgments
* [Based on MacOs style](https://www.gnome-look.org/p/2112595)
