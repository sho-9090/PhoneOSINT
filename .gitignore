#!/usr/bin/env python3
"""
PhoneOSINT - Terminal-based OSINT tool for phone numbers.
"""

import os
from typing import List

import colorama
from colorama import Fore, Style
import phonenumbers
from phonenumbers import carrier, geocoder, timezone

colorama.init(autoreset=True)

REPORT_FOLDER = "OSINT_Reports"
VERSION = "1.0.0"


def ensure_reports_folder() -> None:
    """Create the reports folder if it doesn't exist."""
    if not os.path.exists(REPORT_FOLDER):
        os.makedirs(REPORT_FOLDER)
        print(Fore.CYAN + f"[*] Created reports folder: {REPORT_FOLDER}")


def single_lookup() -> None:
    """Perform a single phone number OSINT lookup."""
    phone_input = input(
        "\nEnter target phone number (with or without +): "
    ).strip()

    try:
        if not phone_input.startswith("+"):
            phone_input = "+" + phone_input

        parsed = phonenumbers.parse(phone_input, None)

        if not phonenumbers.is_valid_number(parsed):
            print(Fore.RED + "[-] Invalid phone number format.")
            return

        print(Fore.CYAN + f"\n[*] Running Intelligence Report for: {phone_input}")
        print("=" * 65)

        region = geocoder.description_for_number(parsed, "en")
        valid = phonenumbers.is_valid_number(parsed)
        carr = carrier.name_for_number(parsed, "en") or "Unknown/Virtual"
        tzones = ", ".join(timezone.time_zones_for_number(parsed))
        num = parsed.national_number
        cc = parsed.country_code

        print(Fore.GREEN + f"[+] Valid Number      : {valid}")
        print(Fore.GREEN + f"[+] Region/Country    : {region}")
        print(Fore.GREEN + f"[+] Carrier           : {carr}")
        print(Fore.GREEN + f"[+] Timezones         : {tzones}")

        links: List[str] = [
            f"Truecaller     : https://www.truecaller.com/search/{cc}/{num}",
            f"Google         : https://www.google.com/search?q={phone_input}",
            f"Whitepages     : https://www.whitepages.com/phone/{num}",
            f"Spokeo         : https://www.spokeo.com/search?q={phone_input}",
            f"FastPeopleSearch: https://www.fastpeoplesearch.com/{phone_input}",
            f"NumLookup      : https://www.numlookup.com/phone/{phone_input}",
            f"BeenVerified   : https://www.beenverified.com/people/{phone_input}",
            f"Facebook       : https://www.facebook.com/search/top?q={phone_input}",
            f"Instagram      : https://www.instagram.com/search/?q={phone_input}",
            f"Twitter/X      : https://twitter.com/search?q={phone_input}",
            f"LinkedIn       : https://www.linkedin.com/search/results/all/?keywords={phone_input}",
            f"TikTok         : https://www.tiktok.com/search?q={phone_input}",
            f"Snapchat       : https://www.snapchat.com/add/{phone_input}",
            f"Reddit         : https://www.reddit.com/search/?q={phone_input}",
        ]

        print(Fore.YELLOW + "\n[*] Reverse Name / Social Search Links:")
        for link in links:
            print(f"  - {link}")

        map_link = f"https://www.google.com/maps/search/{region.replace(' ', '+')}"
        print(Fore.YELLOW + "\n[*] Geocoding / Map:")
        print(f"  - Google Maps    : {map_link}")

        # Save report
        save = input("\nSave report to file? (y/n): ").lower().strip()
        if save == "y":
            ensure_reports_folder()
            safe_phone = phone_input.replace("+", "")
            filename = os.path.join(REPORT_FOLDER, f"osint_{safe_phone}.txt")

            with open(filename, "w", encoding="utf-8") as f:
                f.write(f"OSINT Report for {phone_input}\n")
                f.write("=" * 50 + "\n")
                f.write(f"Valid Number   : {valid}\n")
                f.write(f"Region/Country : {region}\n")
                f.write(f"Carrier        : {carr}\n")
                f.write(f"Timezones      : {tzones}\n\n")
                f.write("Reverse Name / Social Search Links:\n")
                for link in links:
                    f.write(f"  - {link}\n")
                f.write(f"\nGeocoding / Map:\n  - Google Maps : {map_link}\n")

            print(Fore.GREEN + f"[+] Full report saved to: {filename}")

        print(Fore.CYAN + "\n[*] Lookup complete.")

    except Exception as e:
        print(Fore.RED + f"[-] Error: {e}")


def main_menu() -> None:
    """Display the main menu and handle user choices."""
    while True:
        print("\n" + "=" * 50)
        print("          CUSTOM OSINT PHONE TOOL - MAIN MENU")
        print(f"                     v{VERSION}")
        print("=" * 50)
        print("1. Single phone number lookup")
        print("2. Batch lookup (from file)   [coming soon]")
        print("3. View saved reports folder")
        print("0. Exit")
        print("=" * 50)

        choice = input("\nChoose an option: ").strip()

        if choice == "1":
            single_lookup()
        elif choice == "2":
            print(Fore.YELLOW + "\n[Feature coming soon!]")
        elif choice == "3":
            ensure_reports_folder()
            print(
                Fore.CYAN
                + f"\nYour reports are saved in the folder: {REPORT_FOLDER}"
            )
            print("Open File Explorer and look for that folder.")
        elif choice == "0":
            print(Fore.GREEN + "\nThanks for using your personal OSINT tool! 👋")
            break
        else:
            print(Fore.RED + "Invalid choice, try again.")


if __name__ == "__main__":
    main_menu()