# Digital-Photo-Studio
Working on a desktop-based application for digital photography and passport photo cropping Integrated camera APIs for image capture Automated image resizing and cropping to standard passport photo dimensions Allow customization of print copies and batch processing Enabled instant sharing via WhatsApp and Email platform APIs
"""
Passport Photo Studio
=====================

This script provides a compact desktop utility that lets students practice common
image-processing workflows needed for professional-looking passport photos. The
app demonstrates how to:

* Build simple GUIs with Tkinter buttons and dialogs.
* Capture frames from a webcam with OpenCV.
* Crop, resize and duplicate images using Pillow (PIL).
* Share the final photo through batch export or traditional email.

The code contains step-by-step comments so that anyone with basic Python knowledge
can follow what is happening and adapt it to their own coursework.
"""

from __future__ import annotations

import os
import tempfile
from datetime import datetime
from pathlib import Path
from typing import Iterable, Optional

import cv2
import smtplib
import time
import tkinter as tk
from tkinter import filedialog, messagebox, simpledialog
from PIL import Image, ImageTk, ImageOps
from email.mime.image import MIMEImage
from email.mime.multipart import MIMEMultipart
from dotenv import load_dotenv


# Load environment variables from a local `.env` file (if present). This keeps API tokens and passwords outside the source code.

load_dotenv()

# --- Application constants (can be modified as per needs) ----------------

PASSPORT_SIZE = (413, 531)  # 35x45 mm at 300 dpi -> width x height in pixels
THUMBNAIL_SIZE = (320, 320)  # Display size inside the Tkinter window
DEFAULT_CAMERA_INDEX = 0  # Laptop webcams usually sit at index 0


def timestamped_filename(
    prefix: str = "photo", extension: str = ".jpg", suffix: str = ""
) -> str:
    """
    Return filenames such as photo_20240420153045.jpg.

    Using timestamps guarantees unique names and makes it easy to see when each
    image was produced during testing.
    """
    suffix_fragment = f"_{suffix}" if suffix else ""
    stamp = datetime.now().strftime("%Y%m%d%H%M%S")
    return f"{prefix}_{stamp}{suffix_fragment}{extension}"


def center_crop_to_passport(image: Image.Image) -> Image.Image:
    """
    Crop an image to the passport aspect ratio and resize it to PASSPORT_SIZE.

    We rely on PIL's ImageOps.fit which automatically:
    1. Scales the image so the short edge matches the target.
    2. Crops the longer edge, keeping the center portion (face area).
    """
    return ImageOps.fit(
        image,
        PASSPORT_SIZE,
        Image.Resampling.LANCZOS,
        centering=(0.5, 0.5),
    )


class PassportPhotoApp:
    """
    Tkinter GUI wrapper around the different image-processing tasks.

    All user-triggered actions live inside methods so the GUI buttons only need
    to call `self.some_action`. This keeps the code modular and easier to test.
    """

    def __init__(self, root: tk.Tk) -> None:
        self.root = root
        self.root.title("Passport Photo Studio")
        self.image: Optional[Image.Image] = None  # Holds the latest loaded photo
        self.photo_label = tk.Label(root)  # Displays thumbnails inside the GUI
        self.photo_label.pack(padx=10, pady=10)
        self.create_ui()

    # --------------------------------------------------------------------- UI ---
    def create_ui(self) -> None:
        """Create and place all action buttons."""
        button_specs = (
            
            ("1. Capture Photo (via Webcam)", self.capture_image),
            ("2. Open Photo (From your machine)", self.open_image),
            ("3. Crop or Resize (Passport Size)", self.crop_resize),
            ("4. Batch Process Folder", self.batch_process),
            ("5. Customize Print Copies", self.print_copies),
            ("6. Share (via Email)", self.share_email),
            
        )
        for label, callback in button_specs:
            tk.Button(self.root, text=label, command=callback).pack(
                fill="x", padx=20, pady=3
            )

    # ----------------------------------------------------------------- Helpers ---
    def _ensure_image_loaded(self) -> bool:
        """Guard method that alerts the user when an action requires an image."""
        if self.image is None:
            messagebox.showinfo("No Image", "Please capture or open an image first.")
            return False
        return True

    def _display_image(self, image: Image.Image, status: Optional[str] = None) -> None:
        """
        Show a nicely scaled preview inside the GUI.

        Pillow -> Tk conversions require keeping a reference (`self.photo_label.image`)
        so Python's garbage collector does not discard the object prematurely.
        """
        preview = image.copy()
        preview.thumbnail(THUMBNAIL_SIZE, Image.Resampling.LANCZOS)
        tk_image = ImageTk.PhotoImage(preview)
        self.photo_label.config(image=tk_image)
        self.photo_label.image = tk_image
        if status:
            self.root.title(f"Passport Photo Studio - {status}")

    def _save_image_dialog(
        self, image: Image.Image, default_name: Optional[str] = None
    ) -> None:
        """Ask the user for a save location and write the image to disk."""
        if default_name is None:
            default_name = timestamped_filename()
        save_path = filedialog.asksaveasfilename(
            defaultextension=".jpg", initialfile=default_name
        )
        if save_path:
            image.save(save_path)
            messagebox.showinfo("Saved", f"Image saved to:\n{save_path}")

    def _run_countdown(self, seconds: int = 5) -> None:
        """Display a simple countdown popup so users can prepare for capture."""
        countdown_window = tk.Toplevel(self.root)
        countdown_window.title("Get Ready")
        countdown_window.grab_set()
        label = tk.Label(
            countdown_window,
            text=f"Capturing in {seconds}",
            font=("Arial", 16, "bold"),
            padx=30,
            pady=20,
        )
        label.pack()
        countdown_window.update()
        for remaining in range(seconds, 0, -1):
            label.config(text=f"Capturing in {remaining}")
            countdown_window.update()
            time.sleep(1)
        countdown_window.destroy()

    # ------------------------------------------------------------ Core actions ---
    def capture_image(self) -> None:
        """Capture a single frame from the webcam with user prompts/countdown."""
        messagebox.showinfo(
            "Webcam Capture",
            "Please look straight into your webcam.\n"
            "A 5-second countdown will start once you press OK.",
        )
        self._run_countdown(5)

        cap = cv2.VideoCapture(DEFAULT_CAMERA_INDEX)
        if not cap.isOpened():
            messagebox.showerror(
                "Camera Error", "Could not access the camera. Check permissions."
            )
            return
        ret, frame = cap.read()
        cap.release()

        if not ret:
            messagebox.showerror(
                "Capture Error", "Failed to capture image. Try again or restart."
            )
            return

        # OpenCV stores images in BGR; convert to RGB before handing to Pillow.
        frame_rgb = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)
        self.image = Image.fromarray(frame_rgb)
        self._display_image(self.image, status="Captured from webcam")
        self._prompt_save_or_retry()

    def open_image(self) -> None:
        """Load an existing image (JPEG/PNG) chosen by the user."""
        path = filedialog.askopenfilename(
            title="Choose an image file",
            filetypes=(("Image Files", "*.jpg *.jpeg *.png"), ("All Files", "*.*")),
        )
        if not path:
            return
        try:
            self.image = Image.open(path)
        except (OSError, FileNotFoundError) as exc:
            messagebox.showerror("Open Error", f"Could not open image:\n{exc}")
            return
        self._display_image(self.image, status=f"Opened {Path(path).name}")

    def crop_resize(self) -> None:
        """Create a single passport-ready image from the currently loaded photo."""
        print("Create a single passport-ready image from the currently loaded photo.")
        
        if not self._ensure_image_loaded():
            return
        processed = center_crop_to_passport(self.image)
        self.image = processed
        self._display_image(self.image, status="Cropped to passport size")
        self._save_image_dialog(processed)

    def batch_process(self) -> None:
        """Apply the passport crop to multiple images selected by the user."""
        print("Apply the passport crop to multiple images selected by the user.")
        
        paths: Iterable[str] = filedialog.askopenfilenames(
            title="Select images to batch process"
        )
        if not paths:
            return
        output_dir = filedialog.askdirectory(title="Select output folder")
        if not output_dir:
            return

        successes = 0
        for index, path in enumerate(paths, start=1):
            try:
                with Image.open(path) as img:
                    result = center_crop_to_passport(img)
                    destination = (
                        Path(output_dir)
                        / timestamped_filename(suffix=f"{index:02d}")
                    )
                    result.save(destination)
                    successes += 1
            except OSError:
                # Skip corrupt files but continue processing the rest.
                continue

        messagebox.showinfo(
            "Batch Complete",
            f"Processed {successes} out of {len(paths)} images.\n"
            f"Files saved to: {output_dir}",
        )

    def print_copies(self) -> None:
        """
        Ask the user how many passport copies to arrange in a single row.

        This is a simple layout demonstration; feel free to extend it by arranging
        multiple rows to fit A4/Letter paper dimensions.
        """
        if not self._ensure_image_loaded():
            return

        copies = simpledialog.askinteger(
            "Print Copies", "How many copies per row?", minvalue=1, maxvalue=10
        )
        if not copies:
            return

        pw, ph = PASSPORT_SIZE
        contact_sheet = Image.new("RGB", (pw * copies, ph), "white")
        for index in range(copies):
            contact_sheet.paste(self.image, (index * pw, 0))

        self._display_image(contact_sheet, status=f"{copies} copies arranged")
        self._save_image_dialog(
            contact_sheet, default_name=timestamped_filename("photo_copies")
        )

    def _prompt_save_or_retry(self) -> None:
        """
        Ask whether to keep the current capture or retry.

        Saving writes straight into the project folder with the standard format.
        """
        if not self._ensure_image_loaded():
            return

        save_now = messagebox.askyesno(
            "Save Photo",
            "Would you like to save this capture?\n"
            "Choose 'No' to retake the photo.",
        )
        if save_now:
            destination = Path.cwd() / timestamped_filename()
            self.image.save(destination)
            messagebox.showinfo("Saved", f"Image stored at:\n{destination}")
        else:
            self.capture_image()

    # ---------------------------------------------------------- Sharing tools ---
    def share_email(self) -> None:
        """Send the current photo as an email attachment using Gmail SMTP."""
        if not self._ensure_image_loaded():
            return

        sender_email = os.getenv("GMAIL_ADDRESS")
        app_password = os.getenv("GMAIL_APP_PASS")
        if not sender_email or not app_password:
            messagebox.showerror(
                "Email Setup",
                "Please set GMAIL_ADDRESS and GMAIL_APP_PASS in your .env file.",
            )
            return

        to_email = simpledialog.askstring("Recipient", "Enter the recipient's email:")
        if not to_email:
            return

        message = MIMEMultipart()
        message["Subject"] = "Digital Photo Studio"
        message["From"] = sender_email
        message["To"] = to_email

        with tempfile.NamedTemporaryFile(suffix=".jpg") as tmp_file:
            self.image.save(tmp_file, format="JPEG")
            tmp_file.seek(0)
            img_data = tmp_file.read()

        attachment = MIMEImage(img_data, name="passport.jpg")
        message.attach(attachment)

        server = None
        try:
            server = smtplib.SMTP("smtp.gmail.com", 587)
            server.starttls()
            server.login(sender_email, app_password)
            server.sendmail(sender_email, [to_email], message.as_string())
        except smtplib.SMTPException as exc:
            messagebox.showerror(
                "Email Error",
                "Could not send email. Double-check your credentials/password.\n"
                f"Details: {exc}",
            )
        else:
            messagebox.showinfo("Email", "Passport photo emailed successfully!")
        finally:
            if server:
                server.quit()


def main() -> None:
    """Entrypoint so the module can be imported without launching the GUI."""
    root = tk.Tk()
    app = PassportPhotoApp(root)
    root.mainloop()


if __name__ == "__main__":
    main()
